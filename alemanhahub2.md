-- ALEMANHA HUB | GAKURAN AUTO PARRY
-- Executor: Delta | Built from the supplied Gakuran dump | M1 + M2

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local ENV = (getgenv and getgenv()) or _G

-- Clean up a previous execution first.
if type(ENV.ALEMANHA_HUB_CLEANUP) == "function" then
    pcall(ENV.ALEMANHA_HUB_CLEANUP)
end

local Settings = {
    Enabled = false,
    ParryDistance = 15,
    ParryRotation = 180,
    Cooldown = 0.18,
    PerfectBlockWindow = 0.125,
    ParryLead = 0.0625,
    BlockHold = 0.13,
    Debug = true,
}

local Connections = {}
local CharacterConnections = {}
local LastParry = 0
local AutoBlockOwned = false
local BlockToken = 0
local EnableToken = 0

local LastPrimarySignal = setmetatable({}, { __mode = "k" })
local LastFallbackSignal = setmetatable({}, { __mode = "k" })
local LastQueuedImpact = setmetatable({}, { __mode = "k" })
local SeenTracks = setmetatable({}, { __mode = "k" })
local AttachedCharacters = setmetatable({}, { __mode = "k" })

local function keepConnection(connection)
    if connection then
        table.insert(Connections, connection)
    end
    return connection
end

local function keepCharacterConnection(character, connection)
    if not CharacterConnections[character] then
        CharacterConnections[character] = {}
    end
    table.insert(CharacterConnections[character], connection)
end

local function safeDisconnect(connection)
    pcall(function()
        connection:Disconnect()
    end)
end

-- Exact module path confirmed in the supplied dump:
-- ReplicatedStorage.CombatSystemClient.Combat.Base.Block
local Block
local BlockModuleOK, BlockModuleResult = pcall(function()
    local combatClient = ReplicatedStorage:WaitForChild("CombatSystemClient", 15)
    local combat = combatClient and combatClient:WaitForChild("Combat", 15)
    local base = combat and combat:WaitForChild("Base", 15)
    local blockModule = base and base:WaitForChild("Block", 15)
    assert(blockModule and blockModule:IsA("ModuleScript"), "Block ModuleScript not found")
    return require(blockModule)
end)

if BlockModuleOK then
    Block = BlockModuleResult
else
    warn("[ALEMANHA HUB] Failed to load Block module: " .. tostring(BlockModuleResult))
end

if type(Block) ~= "table" or type(Block.Block) ~= "function" or type(Block.Unblock) ~= "function" then
    warn("[ALEMANHA HUB] Block.Block / Block.Unblock are unavailable. Auto Parry cannot run.")
end

-- Game modules used to identify the opponent's actual M2 animation and its hit delay.
local CombatAnimationUtils
local CombatConfig
local CombatStepUtils
local CombatAwakenedUtils

pcall(function()
    CombatAnimationUtils = require(ReplicatedStorage.Shared.Utils.CombatAnimationUtils)
end)
pcall(function()
    CombatConfig = require(ReplicatedStorage.Shared.Config.CombatConfig)
end)
pcall(function()
    CombatStepUtils = require(ReplicatedStorage.Shared.Utils.CombatStepUtils)
end)
pcall(function()
    CombatAwakenedUtils = require(ReplicatedStorage.Shared.Utils.CombatAwakenedUtils)
end)

local function log(...)
    if Settings.Debug then
        print("[ALEMANHA HUB]", ...)
    end
end

local function getCharacter()
    return LocalPlayer.Character
end

local function getRoot(character)
    if not character then
        return nil
    end

    local root = character:FindFirstChild("HumanoidRootPart")
    if root and root:IsA("BasePart") then
        return root
    end
    return nil
end

local function getDistance(attacker)
    local localCharacter = getCharacter()
    local attackerRoot = getRoot(attacker)
    local localRoot = getRoot(localCharacter)

    if not attackerRoot or not localRoot then
        return math.huge
    end

    return (attackerRoot.Position - localRoot.Position).Magnitude
end

-- Rotation is measured around the local character's facing direction.
-- 90 degrees = narrow front cone (+/- 45 degrees).
-- 180 degrees = front half of the character (+/- 90 degrees).
-- 360 degrees = all directions, including behind the character.
local function isInsideParryRotation(attacker)
    local rotation = Settings.ParryRotation
    if rotation >= 360 then
        return true
    end

    local localRoot = getRoot(getCharacter())
    local attackerRoot = getRoot(attacker)
    if not localRoot or not attackerRoot then
        return false
    end

    local offset = attackerRoot.Position - localRoot.Position
    local horizontalOffset = Vector3.new(offset.X, 0, offset.Z)
    if horizontalOffset.Magnitude < 0.001 then
        return true
    end

    local look = localRoot.CFrame.LookVector
    local horizontalLook = Vector3.new(look.X, 0, look.Z)
    if horizontalLook.Magnitude < 0.001 then
        return true
    end

    local dot = math.clamp(horizontalLook.Unit:Dot(horizontalOffset.Unit), -1, 1)
    local angle = math.deg(math.acos(dot))
    return angle <= (rotation * 0.5)
end

local function isValidTarget(attacker)
    if not attacker or not attacker:IsA("Model") or attacker == getCharacter() then
        return false
    end

    if not attacker:IsDescendantOf(Workspace) then
        return false
    end

    local humanoid = attacker:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health <= 0 or not getRoot(attacker) then
        return false
    end

    if attacker:GetAttribute("Ragdoll") == true or attacker:GetAttribute("Dead") == true then
        return false
    end

    if getDistance(attacker) > Settings.ParryDistance then
        return false
    end

    return isInsideParryRotation(attacker)
end

local function getOneWayPing()
    local ok, ping = pcall(function()
        return LocalPlayer:GetNetworkPing()
    end)

    if ok and type(ping) == "number" then
        -- Player:GetNetworkPing returns round-trip latency; estimate one-way as RTT / 2.
        return math.clamp(ping * 0.5, 0, 0.125)
    end

    return 0
end

local function canStartParry()
    if not Settings.Enabled or type(Block) ~= "table" then
        return false
    end

    local character = getCharacter()
    if not character then
        return false
    end

    if character:GetAttribute("BlockCooldown") == true
        or character:GetAttribute("GuardBroken") == true
        or character:GetAttribute("Ragdoll") == true
        or character:GetAttribute("Stunned") == true
        or character:GetAttribute("ParryWindowDisabled") == true
        or character:GetAttribute("CantAnything") == true then
        return false
    end

    -- Do not cancel a manually-held block from the player.
    if character:GetAttribute("Blocking") == true and not AutoBlockOwned then
        return false
    end

    return true
end

local function performParry(attacker, attackType)
    if not canStartParry() or not isValidTarget(attacker) then
        return
    end

    local now = os.clock()
    if now - LastParry < Settings.Cooldown then
        return
    end

    local character = getCharacter()
    if not character then
        return
    end

    -- Refresh an Auto Parry tap if a second attack arrives while our tap is held.
    if AutoBlockOwned then
        pcall(Block.Unblock)
        AutoBlockOwned = false
    end

    local ok, err = pcall(function()
        Block.Block()
    end)

    if not ok then
        warn("[ALEMANHA HUB] Block.Block failed: " .. tostring(err))
        return
    end

    LastParry = now
    log("Parry input:", attackType, "from", attacker.Name)

    -- Block.Block can also submit a buffered parry without entering the held
    -- Blocking state. Only call Unblock for a tap that this script actually owns.
    if character:GetAttribute("Blocking") ~= true then
        return
    end

    AutoBlockOwned = true
    BlockToken = BlockToken + 1
    local thisToken = BlockToken

    task.delay(Settings.BlockHold, function()
        if thisToken ~= BlockToken or not AutoBlockOwned then
            return
        end

        AutoBlockOwned = false
        if getCharacter() == character then
            pcall(Block.Unblock)
        end
    end)
end

-- Delay is measured from the local detection moment. The outbound one-way ping
-- is subtracted so the server receives the block close to the predicted impact.
local function queueParryAfter(attacker, remainingSeconds, attackType, primary)
    if not Settings.Enabled or type(remainingSeconds) ~= "number" then
        return
    end

    if not isValidTarget(attacker) then
        return
    end

    if primary then
        LastPrimarySignal[attacker] = os.clock()
    end

    local delay = remainingSeconds - getOneWayPing() - Settings.ParryLead
    delay = math.clamp(delay, 0, 1.25)
    local scheduledEnableToken = EnableToken

    task.delay(delay, function()
        if not Settings.Enabled or scheduledEnableToken ~= EnableToken then
            return
        end
        performParry(attacker, attackType)
    end)
end

-- M1: the dump confirms the server broadcasts:
-- "M1Windup", character, animationId, serverStartTime, serverHitTime,
-- hitboxDelay, animationSpeed.
local function connectM1Windup()
    local shared = ReplicatedStorage:WaitForChild("Shared", 15)
    local network = shared and shared:WaitForChild("Network", 15)
    local remote = network and network:WaitForChild("CombatBroadcastURE", 15)

    if not remote or not remote:IsA("UnreliableRemoteEvent") then
        warn("[ALEMANHA HUB] CombatBroadcastURE not found; M1 windup detection is unavailable.")
        return
    end

    keepConnection(remote.OnClientEvent:Connect(function(eventName, attacker, animationId, serverStartTime, serverHitTime)
        if eventName ~= "M1Windup" or not Settings.Enabled then
            return
        end

        if typeof(attacker) ~= "Instance" or not attacker:IsA("Model") then
            return
        end

        if typeof(serverHitTime) ~= "number" then
            return
        end

        if not isValidTarget(attacker) then
            return
        end

        local previousImpact = LastQueuedImpact[attacker]
        if type(previousImpact) == "number" and math.abs(previousImpact - serverHitTime) < 0.055 then
            return
        end
        LastQueuedImpact[attacker] = serverHitTime

        local secondsUntilImpact = serverHitTime - Workspace:GetServerTimeNow()
        queueParryAfter(attacker, secondsUntilImpact, "M1", true)
    end))

    log("M1Windup listener connected.")
end

local function normalizedAnimationId(animationId)
    if type(animationId) ~= "string" then
        return ""
    end
    return string.match(animationId, "%d+") or animationId
end

local function getStyleInfo(character)
    local style = "basic"
    local configKey = style

    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatStyleForCharacter) == "function" then
        local ok, result = pcall(CombatAnimationUtils.GetCombatStyleForCharacter, character)
        if ok and type(result) == "string" and result ~= "" then
            style = string.lower(result)
            configKey = style
        end
    end

    if CombatAwakenedUtils and type(CombatAwakenedUtils.ConfigKey) == "function" then
        local ok, result = pcall(CombatAwakenedUtils.ConfigKey, character, style)
        if ok and type(result) == "string" and result ~= "" then
            configKey = result
        end
    end

    return style, configKey
end

local function getM2AnimationIndex(character)
    local idSet = {}
    local nameSet = {
        m2 = true,
        m2miss = true,
        momentumm2 = true,
    }

    local style, configKey = getStyleInfo(character)

    local function addFolder(folder)
        if not folder then
            return
        end

        for _, child in ipairs(folder:GetChildren()) do
            if child:IsA("Animation") then
                local lowerName = string.lower(child.Name)
                if nameSet[lowerName] or string.find(lowerName, "m2", 1, true) then
                    nameSet[lowerName] = true
                    local id = normalizedAnimationId(child.AnimationId)
                    if id ~= "" then
                        idSet[id] = true
                    end
                end
            end
        end
    end

    if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatAnimsFolderForCharacter) == "function" then
        local ok, folder = pcall(CombatAnimationUtils.GetCombatAnimsFolderForCharacter, character)
        if ok then
            addFolder(folder)
        end
    end

    if CombatAwakenedUtils and type(CombatAwakenedUtils.GetAnimsFolder) == "function" then
        local ok, folder = pcall(CombatAwakenedUtils.GetAnimsFolder, style)
        if ok then
            addFolder(folder)
        end
    end

    -- Include style-specific M2 animation names from CombatConfig.M2Variants.
    if CombatConfig and type(CombatConfig.GetStyleM2Variants) == "function" then
        for _, key in ipairs({ configKey, style }) do
            local ok, variants = pcall(CombatConfig.GetStyleM2Variants, key)
            if ok and type(variants) == "table" then
                for _, variant in pairs(variants) do
                    if type(variant) == "table" and type(variant.Anim) == "string" then
                        local variantName = variant.Anim
                        nameSet[string.lower(variantName)] = true

                        local foldersToSearch = {}
                        if CombatAnimationUtils and type(CombatAnimationUtils.GetCombatAnimsFolderForCharacter) == "function" then
                            local folderOK, folder = pcall(CombatAnimationUtils.GetCombatAnimsFolderForCharacter, character)
                            if folderOK and folder then
                                table.insert(foldersToSearch, folder)
                            end
                        end
                        if CombatAwakenedUtils and type(CombatAwakenedUtils.GetAnimsFolder) == "function" then
                            local folderOK, folder = pcall(CombatAwakenedUtils.GetAnimsFolder, style)
                            if folderOK and folder then
                                table.insert(foldersToSearch, folder)
                            end
                        end

                        for _, folder in ipairs(foldersToSearch) do
                            local animation = folder:FindFirstChild(variantName)
                            if animation and animation:IsA("Animation") then
                                local id = normalizedAnimationId(animation.AnimationId)
                                if id ~= "" then
                                    idSet[id] = true
                                end
                            end
                        end
                    end
                end
            end
        end
    end

    return idSet, nameSet
end

local function isM2Track(character, track)
    local animation
    local ok = pcall(function()
        animation = track.Animation
    end)
    if not ok or not animation then
        return false
    end

    local animationId = normalizedAnimationId(animation.AnimationId)
    local animationName = string.lower(animation.Name or "")
    local idSet, nameSet = getM2AnimationIndex(character)

    if animationId ~= "" and idSet[animationId] then
        return true
    end

    if nameSet[animationName] then
        return true
    end

    -- Fallback only when style assets are not available to this client.
    if next(idSet) == nil then
        return animationName == "m2"
            or animationName == "m2miss"
            or animationName == "momentumm2"
            or string.match(animationName, "^m2[%w_]*$") ~= nil
    end

    return false
end

local function getM2RemainingDelay(character, track)
    -- Use the same default hitbox delay as the game's CombatConfig.
    -- Do not clamp this to M2.MinWindup: the game's M2 client uses the
    -- style-specific hitbox delay directly, scaled by the animation speed.
    local delay = 0.3
    if CombatConfig and type(CombatConfig.M2) == "table"
        and type(CombatConfig.M2.DefaultHitboxDelay) == "number" then
        delay = CombatConfig.M2.DefaultHitboxDelay
    end

    local style, configKey = getStyleInfo(character)

    if CombatConfig then
        local variantId
        if CombatStepUtils and type(CombatStepUtils.ResolveM2VariantId) == "function" then
            local ok, result = pcall(CombatStepUtils.ResolveM2VariantId, style, character)
            if ok then
                variantId = result
            end
        end

        local baseDelay = nil
        if type(CombatConfig.GetStyleM2HitboxDelay) == "function" then
            local hakariDouble = style == "hakari" and character:GetAttribute("HakariM2DoubleWindow") == true
            local ok, result = pcall(CombatConfig.GetStyleM2HitboxDelay, configKey, hakariDouble, variantId)
            if not ok or type(result) ~= "number" then
                ok, result = pcall(CombatConfig.GetStyleM2HitboxDelay, style, hakariDouble, variantId)
            end
            if ok and type(result) == "number" then
                baseDelay = result
            end
        end

        local speed = 1
        pcall(function()
            if type(track.Speed) == "number" and track.Speed > 0.05 then
                speed = track.Speed
            end
        end)

        if baseDelay and type(CombatConfig.GetScaledHitboxDelay) == "function" then
            local ok, scaled = pcall(CombatConfig.GetScaledHitboxDelay, baseDelay, speed)
            if ok and type(scaled) == "number" then
                delay = scaled
            end
        elseif baseDelay then
            delay = baseDelay / speed
        end
    end

    local speed = 1
    local timePosition = 0
    pcall(function()
        if type(track.Speed) == "number" and track.Speed > 0.05 then
            speed = track.Speed
        end
        if type(track.TimePosition) == "number" then
            timePosition = track.TimePosition
        end
    end)

    local elapsed = math.max(0, timePosition / speed)
    return math.max(0, delay - elapsed)
end

local function handleM2Track(character, track)
    if not Settings.Enabled or SeenTracks[track] then
        return
    end

    if not isM2Track(character, track) then
        return
    end

    SeenTracks[track] = true
    if not isValidTarget(character) then
        return
    end

    local remaining = getM2RemainingDelay(character, track)
    queueParryAfter(character, remaining, "M2", true)
end

local function attributeFallback(character, attributeName)
    if not Settings.Enabled or not isValidTarget(character) then
        return
    end

    local now = os.clock()
    if now - (LastFallbackSignal[character] or 0) < 0.20 then
        return
    end

    -- Let authoritative M1Windup / M2 animation signals win when they arrive.
    task.delay(0.06, function()
        if not Settings.Enabled or not isValidTarget(character) then
            return
        end

        if now - (LastPrimarySignal[character] or -math.huge) < 0.22 then
            return
        end

        local fallbackDelay = 0.32
        if attributeName == "M2" or character:GetAttribute("M2") == true then
            fallbackDelay = 0.4
        elseif attributeName == "M1" or character:GetAttribute("M1") == true then
            fallbackDelay = 0.30
        end

        LastFallbackSignal[character] = os.clock()
        queueParryAfter(character, fallbackDelay, "CombatAttacking fallback", false)
    end)
end

local function attachCharacter(player, character)
    if not character or AttachedCharacters[character] or player == LocalPlayer then
        return
    end
    AttachedCharacters[character] = true

    for _, attributeName in ipairs({ "M1", "M2", "CombatAttacking" }) do
        local wasActive = character:GetAttribute(attributeName) == true
        keepCharacterConnection(character, character:GetAttributeChangedSignal(attributeName):Connect(function()
            local isActive = character:GetAttribute(attributeName) == true
            if isActive and not wasActive then
                attributeFallback(character, attributeName)
            end
            wasActive = isActive
        end))

        if wasActive then
            attributeFallback(character, attributeName)
        end
    end

    task.spawn(function()
        local humanoid = character:FindFirstChildOfClass("Humanoid") or character:WaitForChild("Humanoid", 10)
        if not humanoid or not character.Parent or player.Character ~= character then
            return
        end

        local function connectAnimator(animator)
            if not animator or not animator:IsA("Animator") then
                return
            end

            keepCharacterConnection(character, animator.AnimationPlayed:Connect(function(track)
                handleM2Track(character, track)
            end))

            -- Catch an M2 track that began just before the Animator listener attached.
            for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
                handleM2Track(character, track)
            end
        end

        local animator = humanoid:FindFirstChildOfClass("Animator")
        if animator then
            connectAnimator(animator)
        else
            keepCharacterConnection(character, humanoid.ChildAdded:Connect(function(child)
                if child:IsA("Animator") then
                    connectAnimator(child)
                end
            end))
        end
    end)
end

local function attachPlayer(player)
    if player == LocalPlayer then
        return
    end

    if player.Character then
        attachCharacter(player, player.Character)
    end

    keepConnection(player.CharacterAdded:Connect(function(character)
        attachCharacter(player, character)
    end))
end

for _, player in ipairs(Players:GetPlayers()) do
    attachPlayer(player)
end

keepConnection(Players.PlayerAdded:Connect(attachPlayer))

keepConnection(Players.PlayerRemoving:Connect(function(player)
    if player.Character then
        local connections = CharacterConnections[player.Character]
        if connections then
            for _, connection in ipairs(connections) do
                safeDisconnect(connection)
            end
            CharacterConnections[player.Character] = nil
        end
    end
end))

connectM1Windup()

-- Compact ALEMANHA HUB interface: Auto Parry + Parry Rotation + Parry Distance.
local GUI_NAME = "ALEMANHA_HUB_GUI"
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = GUI_NAME
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 9999

local guiParent
if type(gethui) == "function" then
    local ok, hiddenGui = pcall(gethui)
    if ok and hiddenGui then
        guiParent = hiddenGui
    end
end

guiParent = guiParent or CoreGui
local parentOK = pcall(function()
    ScreenGui.Parent = guiParent
end)
if not parentOK then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(296, 184)
Main.Position = UDim2.new(0.5, -148, 0.5, -92)
Main.BackgroundColor3 = Color3.fromRGB(0, 0, 1)
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 8)
MainCorner.Parent = Main

local MainStroke = Instance.new("UIStroke")
MainStroke.Color = Color3.fromRGB(58, 0, 0)
MainStroke.Thickness = 1.2
MainStroke.Transparency = 0.12
MainStroke.Parent = Main

local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Size = UDim2.new(1, -20, 0, 35)
Header.Position = UDim2.fromOffset(10, 8)
Header.BackgroundTransparency = 1
Header.Parent = Main

local Flag = Instance.new("Frame")
Flag.Name = "GermanFlag"
Flag.Size = UDim2.fromOffset(23, 15)
Flag.Position = UDim2.fromOffset(0, 9)
Flag.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Flag.BorderSizePixel = 0
Flag.Parent = Header

local FlagCorner = Instance.new("UICorner")
FlagCorner.CornerRadius = UDim.new(0, 2)
FlagCorner.Parent = Flag

local function addFlagStripe(name, color, y)
    local stripe = Instance.new("Frame")
    stripe.Name = name
    stripe.Size = UDim2.new(1, 0, 1 / 3, 0)
    stripe.Position = UDim2.new(0, 0, y, 0)
    stripe.BackgroundColor3 = color
    stripe.BorderSizePixel = 0
    stripe.Parent = Flag
end

addFlagStripe("Black", Color3.fromRGB(0, 0, 0), 0)
addFlagStripe("Red", Color3.fromRGB(190, 0, 0), 1 / 3)
addFlagStripe("Gold", Color3.fromRGB(255, 190, 0), 2 / 3)

local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, -32, 1, 0)
Title.Position = UDim2.fromOffset(32, 0)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.Text = "ALEMANHA HUB"
Title.TextColor3 = Color3.fromRGB(125, 12, 12)
Title.TextSize = 17
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local Divider = Instance.new("Frame")
Divider.Name = "Divider"
Divider.Size = UDim2.new(1, -20, 0, 1)
Divider.Position = UDim2.fromOffset(10, 48)
Divider.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
Divider.BorderSizePixel = 0
Divider.Parent = Main

local Toggle = Instance.new("TextButton")
Toggle.Name = "AutoParryToggle"
Toggle.Size = UDim2.new(1, -20, 0, 36)
Toggle.Position = UDim2.fromOffset(10, 56)
Toggle.BackgroundColor3 = Color3.fromRGB(12, 12, 13)
Toggle.BorderSizePixel = 0
Toggle.AutoButtonColor = false
Toggle.Text = ""
Toggle.Parent = Main

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 6)
ToggleCorner.Parent = Toggle

local ToggleStroke = Instance.new("UIStroke")
ToggleStroke.Color = Color3.fromRGB(42, 42, 44)
ToggleStroke.Thickness = 1
ToggleStroke.Parent = Toggle

local FeatureName = Instance.new("TextLabel")
FeatureName.Name = "FeatureName"
FeatureName.Size = UDim2.new(1, -90, 1, 0)
FeatureName.Position = UDim2.fromOffset(12, 0)
FeatureName.BackgroundTransparency = 1
FeatureName.Font = Enum.Font.GothamMedium
FeatureName.Text = "Auto Parry"
FeatureName.TextColor3 = Color3.fromRGB(238, 238, 238)
FeatureName.TextSize = 14
FeatureName.TextXAlignment = Enum.TextXAlignment.Left
FeatureName.Parent = Toggle

local State = Instance.new("TextLabel")
State.Name = "State"
State.Size = UDim2.fromOffset(48, 25)
State.Position = UDim2.new(1, -60, 0.5, -12)
State.BackgroundColor3 = Color3.fromRGB(35, 35, 37)
State.BorderSizePixel = 0
State.Font = Enum.Font.GothamBold
State.Text = "OFF"
State.TextColor3 = Color3.fromRGB(180, 180, 180)
State.TextSize = 11
State.Parent = Toggle

local StateCorner = Instance.new("UICorner")
StateCorner.CornerRadius = UDim.new(0, 5)
StateCorner.Parent = State

local function updateToggle()
    if Settings.Enabled then
        State.Text = "ON"
        State.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
        State.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleStroke.Color = Color3.fromRGB(95, 12, 12)
    else
        State.Text = "OFF"
        State.BackgroundColor3 = Color3.fromRGB(35, 35, 37)
        State.TextColor3 = Color3.fromRGB(180, 180, 180)
        ToggleStroke.Color = Color3.fromRGB(42, 42, 44)
    end
end

local function setEnabled(enabled)
    local nextEnabled = enabled == true
    if Settings.Enabled and not nextEnabled then
        EnableToken = EnableToken + 1 -- Cancel queued parries when switched OFF.
    end
    Settings.Enabled = nextEnabled
    updateToggle()

    if not Settings.Enabled and AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        BlockToken = BlockToken + 1
        pcall(Block.Unblock)
    end

    log("Auto Parry:", Settings.Enabled and "ON" or "OFF")
end

keepConnection(Toggle.Activated:Connect(function()
    setEnabled(not Settings.Enabled)
end))
updateToggle()

-- Small settings rows matching the supplied reference images.
local function createSelectorRow(rowName, labelText, y, initialValue)
    local row = Instance.new("Frame")
    row.Name = rowName
    row.Size = UDim2.new(1, -20, 0, 32)
    row.Position = UDim2.fromOffset(10, y)
    row.BackgroundColor3 = Color3.fromRGB(12, 12, 13)
    row.BorderSizePixel = 0
    row.Parent = Main

    local rowCorner = Instance.new("UICorner")
    rowCorner.CornerRadius = UDim.new(0, 5)
    rowCorner.Parent = row

    local rowStroke = Instance.new("UIStroke")
    rowStroke.Color = Color3.fromRGB(35, 35, 37)
    rowStroke.Thickness = 1
    rowStroke.Parent = row

    local marker = Instance.new("Frame")
    marker.Name = "Marker"
    marker.Size = UDim2.fromOffset(8, 8)
    marker.Position = UDim2.fromOffset(10, 12)
    marker.BackgroundColor3 = Color3.fromRGB(58, 0, 0)
    marker.BorderSizePixel = 0
    marker.Parent = row

    local markerCorner = Instance.new("UICorner")
    markerCorner.CornerRadius = UDim.new(0, 1)
    markerCorner.Parent = marker

    local label = Instance.new("TextLabel")
    label.Name = "Label"
    label.Size = UDim2.new(1, -160, 1, 0)
    label.Position = UDim2.fromOffset(26, 0)
    label.BackgroundTransparency = 1
    label.Font = Enum.Font.Gotham
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = row

    local function makeStepButton(buttonName, buttonText, x)
        local button = Instance.new("TextButton")
        button.Name = buttonName
        button.Size = UDim2.fromOffset(18, 22)
        button.Position = UDim2.new(0, x, 0.5, -11)
        button.BackgroundColor3 = Color3.fromRGB(25, 25, 27)
        button.BorderSizePixel = 0
        button.AutoButtonColor = true
        button.Font = Enum.Font.GothamBold
        button.Text = buttonText
        button.TextColor3 = Color3.fromRGB(225, 225, 225)
        button.TextSize = 13
        button.Parent = row

        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 4)
        corner.Parent = button
        return button
    end

    local minus = makeStepButton("Decrease", "-", 158)

    local value = Instance.new("TextLabel")
    value.Name = "Value"
    value.Size = UDim2.fromOffset(64, 22)
    value.Position = UDim2.new(0, 180, 0.5, -11)
    value.BackgroundColor3 = Color3.fromRGB(20, 20, 22)
    value.BorderSizePixel = 0
    value.Font = Enum.Font.GothamMedium
    value.Text = initialValue
    value.TextColor3 = Color3.fromRGB(190, 190, 190)
    value.TextSize = 11
    value.TextXAlignment = Enum.TextXAlignment.Center
    value.Parent = row

    local valueCorner = Instance.new("UICorner")
    valueCorner.CornerRadius = UDim.new(0, 4)
    valueCorner.Parent = value

    local plus = makeStepButton("Increase", "+", 254)
    return row, minus, plus, value
end

local rotationRow, rotationMinus, rotationPlus, rotationValue = createSelectorRow(
    "ParryRotationRow", "Parry Rotation", 100, tostring(Settings.ParryRotation) .. "°"
)

local distanceRow, distanceMinus, distancePlus, distanceValue = createSelectorRow(
    "ParryDistanceRow", "Parry Distance", 139, tostring(Settings.ParryDistance) .. " studs"
)

local rotationOptions = { 90, 180, 360 }
local function changeRotation(step)
    local currentIndex = 1
    for index, option in ipairs(rotationOptions) do
        if option == Settings.ParryRotation then
            currentIndex = index
            break
        end
    end

    local nextIndex = ((currentIndex - 1 + step) % #rotationOptions) + 1
    Settings.ParryRotation = rotationOptions[nextIndex]
    rotationValue.Text = tostring(Settings.ParryRotation) .. "°"
    log("Parry Rotation:", Settings.ParryRotation)
end

local function changeDistance(step)
    Settings.ParryDistance = math.clamp(Settings.ParryDistance + step, 1, 15)
    distanceValue.Text = tostring(Settings.ParryDistance) .. " studs"
    log("Parry Distance:", Settings.ParryDistance)
end

keepConnection(rotationMinus.Activated:Connect(function() changeRotation(-1) end))
keepConnection(rotationPlus.Activated:Connect(function() changeRotation(1) end))
keepConnection(distanceMinus.Activated:Connect(function() changeDistance(-1) end))
keepConnection(distancePlus.Activated:Connect(function() changeDistance(1) end))

-- Drag the compact panel by its header (mouse and touch).
do
    local dragging = false
    local dragInput
    local dragStart
    local startPosition

    keepConnection(Header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPosition = Main.Position

            local endedConnection
            endedConnection = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    if endedConnection then
                        endedConnection:Disconnect()
                    end
                end
            end)
        end
    end))

    keepConnection(Header.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end))

    keepConnection(UserInputService.InputChanged:Connect(function(input)
        if dragging and dragInput and input == dragInput then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end))
end

-- Global cleanup used when the script is executed again.
ENV.ALEMANHA_HUB_CLEANUP = function()
    Settings.Enabled = false

    if AutoBlockOwned and type(Block) == "table" then
        AutoBlockOwned = false
        pcall(Block.Unblock)
    end

    for _, connection in ipairs(Connections) do
        safeDisconnect(connection)
    end

    for _, connections in pairs(CharacterConnections) do
        for _, connection in ipairs(connections) do
            safeDisconnect(connection)
        end
    end

    pcall(function()
        ScreenGui:Destroy()
    end)
end

log("Loaded. Auto Parry starts OFF. Rotation filter and 1-15 stud distance filter are ready for M1/M2 signals.")
