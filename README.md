local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local myName = player.Name

-- ==================== WINDUI ====================
local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

local Window = WindUI:CreateWindow({
    Title = "Duels + AutoFarm",
    Author = "Full Version",
    Folder = "DuelsAutoFarm",
    Theme = "Dark",
    Size = UDim2.fromOffset(580, 460),
    Transparent = true,
    Resizable = true,
})

-- ==================== VARIABLES ====================
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

local BEST_ITEM = nil
local BEST_VALUE = -math.huge
local BEST_PROMPT = nil

local savedPoint1 = nil
local savedPoint2 = nil
local spawnPoint = nil

local isBusy = false
local autoStealEnabled = false
local autoRomperEnabled = false
local autoPiggyEnabled = false
local noclipEnabled = false
local shiftLockEnabled = false

local noclipConnection = nil
local shiftLockConnection = nil
local hitboxSize = 10
local selectedPlayer = nil

local vaultRemote = ReplicatedStorage:FindFirstChild("VaultAssets") and ReplicatedStorage.VaultAssets:FindFirstChild("Remote")
local piggyRemote = ReplicatedStorage:FindFirstChild("PiggyAssets") and ReplicatedStorage.PiggyAssets:FindFirstChild("Remote")

-- ==================== FUNCIONES ====================
local function getHRP()
    return player.Character and player.Character:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid()
    return player.Character and player.Character:FindFirstChildOfClass("Humanoid")
end

local function notify(title, content, duration)
    WindUI:Notify({
        Title = title or "Info",
        Content = content or "",
        Duration = duration or 3
    })
end

-- Tween alto (sube → viaja alto → baja)
local function stopTween(targetCF, duration)
    duration = duration or 3.2
    local hrp = getHRP()
    if not hrp or not targetCF then return end

    local startPos = hrp.Position
    local endPos = targetCF.Position
    local height = 18

    local upCF = CFrame.new(startPos + Vector3.new(0, height, 0))
    local t1 = TweenService:Create(hrp, TweenInfo.new(duration * 0.25, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {CFrame = upCF})
    t1:Play() t1.Completed:Wait()

    local highCF = CFrame.new(endPos + Vector3.new(0, height, 0))
    local t2 = TweenService:Create(hrp, TweenInfo.new(duration * 0.45, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {CFrame = highCF})
    t2:Play() t2.Completed:Wait()

    local t3 = TweenService:Create(hrp, TweenInfo.new(duration * 0.30, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {CFrame = targetCF})
    t3:Play() t3.Completed:Wait()
end

local function smartTween(targetCF, duration)
    duration = duration or 3.2
    local hrp = getHRP()
    if not hrp or not targetCF then return end

    local startPos = hrp.Position
    local endPos = targetCF.Position
    local height = 14

    local upCF   = CFrame.new(startPos + Vector3.new(0, height, 0))
    local highCF = CFrame.new(endPos + Vector3.new(0, height, 0))
    local midPos = (startPos + endPos) / 2 + Vector3.new(0, height + 3, 0)

    local t1 = TweenService:Create(hrp, TweenInfo.new(duration * 0.22, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), {CFrame = upCF})
    t1:Play() t1.Completed:Wait()

    local t2 = TweenService:Create(hrp, TweenInfo.new(duration * 0.30, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {CFrame = CFrame.new(midPos)})
    t2:Play() t2.Completed:Wait()

    local t3 = TweenService:Create(hrp, TweenInfo.new(duration * 0.28, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {CFrame = highCF})
    t3:Play() t3.Completed:Wait()

    local t4 = TweenService:Create(hrp, TweenInfo.new(duration * 0.20, Enum.EasingStyle.Sine, Enum.EasingDirection.In), {CFrame = targetCF})
    t4:Play() t4.Completed:Wait()
end

local function normalTween(targetCF, duration)
    duration = duration or 2.2
    local hrp = getHRP()
    if not hrp or not targetCF then return end

    local tween = TweenService:Create(hrp, TweenInfo.new(duration, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
        CFrame = targetCF
    })
    tween:Play()
    tween.Completed:Wait()
end

local function forceTP(cf)
    local hrp = getHRP()
    if hrp and cf then
        hrp.CFrame = cf
    end
end

local function getCashPerSecond(item)
    local value = item:GetAttribute("CashPerSecond")
    if typeof(value) == "number" then return value end
    local valObj = item:FindFirstChild("CashPerSecond")
    if valObj and valObj:IsA("ValueBase") then return valObj.Value end
    return nil
end

local function findStealPrompt(stand)
    local itemOrigin = stand:FindFirstChild("ItemOrigin")
    if itemOrigin then
        local stealItem = itemOrigin:FindFirstChild("StealItem")
        if stealItem then
            local prompt = stealItem:FindFirstChildOfClass("ProximityPrompt")
            if prompt then return prompt end
            if stealItem:IsA("ProximityPrompt") then return stealItem end
        end
    end
    for _, desc in ipairs(stand:GetDescendants()) do
        if desc:IsA("ProximityPrompt") then
            local name = string.lower(desc.Name)
            local parentName = string.lower(desc.Parent and desc.Parent.Name or "")
            if name:find("steal") or parentName:find("steal") or name:find("rob") then
                return desc
            end
        end
    end
    return nil
end

local function isMyPlot(plot)
    local owner = plot:FindFirstChild("Owner")
    if not owner then return false end
    if owner:IsA("StringValue") then
        return owner.Value == myName
    elseif owner:IsA("ObjectValue") and owner.Value then
        if typeof(owner.Value) == "Instance" and owner.Value:IsA("Player") then
            return owner.Value.Name == myName
        end
        return tostring(owner.Value) == myName
    elseif owner:IsA("ValueBase") then
        return tostring(owner.Value) == myName
    end
    return false
end

local function FindMyPlot()
    for i = 1, 6 do
        local plot = Workspace:FindFirstChild("Plot" .. i)
        if plot and isMyPlot(plot) then
            return "Plot" .. i, plot
        end
    end
    return nil, nil
end

local function findBestItem()
    BEST_ITEM = nil
    BEST_VALUE = -math.huge
    BEST_PROMPT = nil

    for i = 1, 6 do
        local plot = Workspace:FindFirstChild("Plot" .. i)
        if plot and not isMyPlot(plot) then
            for _, child in ipairs(plot:GetChildren()) do
                if child.Name:match("^Stand%d+$") then
                    local displayedItems = child:FindFirstChild("DisplayedItems")
                    if displayedItems then
                        for _, item in ipairs(displayedItems:GetChildren()) do
                            local cps = getCashPerSecond(item)
                            if typeof(cps) == "number" and cps > BEST_VALUE then
                                BEST_VALUE = cps
                                BEST_ITEM = item
                                BEST_PROMPT = findStealPrompt(child)
                            end
                        end
                    end
                end
            end
        end
    end
end

local function firePrompt(prompt)
    if not prompt or not prompt:IsA("ProximityPrompt") then return end
    pcall(function() prompt:InputHoldBegin() end)
    task.wait(math.max(prompt.HoldDuration or 0.5, 0.45))
    pcall(function() prompt:InputHoldEnd() end)
end

local function setNoclip(state)
    noclipEnabled = state
    if noclipConnection then
        noclipConnection:Disconnect()
        noclipConnection = nil
    end
    if state then
        noclipConnection = RunService.Stepped:Connect(function()
            local char = player.Character
            if not char then return end
            for _, part in ipairs(char:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end)
    end
end

local function setShiftLock(state)
    shiftLockEnabled = state
    if shiftLockConnection then
        shiftLockConnection:Disconnect()
        shiftLockConnection = nil
    end

    if state then
        UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        shiftLockConnection = RunService.RenderStepped:Connect(function()
            local char = player.Character
            if not char then return end
            local hrp = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hrp and hum and hum.Health > 0 then
                local cam = Workspace.CurrentCamera
                local look = cam.CFrame.LookVector
                local flatLook = Vector3.new(look.X, 0, look.Z)
                if flatLook.Magnitude > 0.05 then
                    hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + flatLook.Unit)
                end
            end
        end)
    else
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
    end
end

local function fireVaultHit()
    if vaultRemote then
        pcall(function() vaultRemote:FireServer("Hit") end)
    end
end

local function applyHitbox()
    local char = player.Character
    if not char then return end
    local tool = char:FindFirstChildOfClass("Tool")
    if tool then
        for _, part in ipairs(tool:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Size = Vector3.new(hitboxSize, hitboxSize, hitboxSize)
                part.Transparency = 0.65
                part.CanCollide = false
            end
        end
    end
end

local function TeleportToBase()
    local plotName, plot = FindMyPlot()
    if not plotName then
        notify("Duels", "Base not found.")
        return
    end
    local baseCF = plot:GetPivot()
    waveTween(baseCF + Vector3.new(0, 5, 0), 4.5, 8, 4)
    notify("Duels", "Base: " .. plotName)
end

local function doSteal(returnToBase)
    findBestItem()
    if not BEST_ITEM then
        notify("Stealer", "No items found")
        return
    end

    local target = BEST_ITEM:IsA("BasePart") and BEST_ITEM or BEST_ITEM:FindFirstChildWhichIsA("BasePart")
    if not target then return end

    smartTween(target.CFrame + Vector3.new(0, -2.3, 0), 3.4)
    if BEST_PROMPT then firePrompt(BEST_PROMPT) end
    task.wait(4.2)

    if returnToBase then
        TeleportToBase()
    end
end

local function autoStealLoop()
    while autoStealEnabled do
        if not isBusy then
            isBusy = true
            pcall(function() doSteal(true) end)
            isBusy = false
        end
        task.wait(2.8)
    end
end

local function autoRomperLoop()
    while autoRomperEnabled do
        fireVaultHit()
        task.wait(0.14)
    end
end

-- ========== PIGGY FARM ==========
local function firePiggyHit(piggy)
    if not piggyRemote or not piggy then return end
    pcall(function()
        piggyRemote:FireServer("Hit", piggy)
    end)
end

local function getPiggyBanks()
    local folder = Workspace:FindFirstChild("PiggyBanks")
    if not folder then return {} end
    local list = {}
    for _, child in ipairs(folder:GetChildren()) do
        if child:IsA("BasePart") or child:IsA("Model") then
            table.insert(list, child)
        end
    end
    return list
end

local function doAutoPiggy()
    local piggies = getPiggyBanks()
    if #piggies == 0 then
        notify("PiggyFarm", "No se encontraron PiggyBanks")
        return
    end

    for _, piggy in ipairs(piggies) do
        if not autoPiggyEnabled then break end

        local targetPart = piggy:IsA("BasePart") and piggy or piggy:FindFirstChildWhichIsA("BasePart")
        if targetPart then
            normalTween(targetPart.CFrame + Vector3.new(0, 3, 0), 2.4)
            task.wait(0.3)

            for i = 1, 8 do
                if not autoPiggyEnabled then break end
                firePiggyHit(piggy)
                task.wait(0.18)
            end
            task.wait(0.4)
        end
    end
end

local function autoPiggyLoop()
    while autoPiggyEnabled do
        if not isBusy then
            isBusy = true
            pcall(doAutoPiggy)
            isBusy = false
        end
        task.wait(2)
    end
end

local function TPBehindPlayer(targetPlr)
    if not targetPlr or not targetPlr.Character then return end
    local targetHRP = targetPlr.Character:FindFirstChild("HumanoidRootPart")
    if targetHRP then
        forceTP(targetHRP.CFrame * CFrame.new(0, 0, 4))
        notify("Players", "TPed behind " .. targetPlr.Name)
    end
end

local function getPlayerList()
    local list = {}
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr \~= player then
            table.insert(list, plr.Name)
        end
    end
    return list
end

-- ==================== TABS ====================
local TabStealer = Window:Tab({
    Title = "Stealer",
    Icon = "sword",
})

local TabDuels = Window:Tab({
    Title = "Duels",
    Icon = "shield",
})

local TabPlayers = Window:Tab({
    Title = "Players",
    Icon = "users",
})

local TabUtils = Window:Tab({
    Title = "Utils",
    Icon = "settings",
})

-- ========== STEALER ==========
TabStealer:Section({ Title = "Best Item" })
local InfoLabel = TabStealer:Paragraph({
    Title = "Status",
    Desc = "Searching..."
})

task.spawn(function()
    while true do
        findBestItem()
        if BEST_ITEM then
            InfoLabel:SetDesc("Best: " .. BEST_ITEM.Name .. " | " .. tostring(BEST_VALUE))
        else
            InfoLabel:SetDesc("No items from other players")
        end
        task.wait(6)
    end
end)

TabStealer:Section({ Title = "Saved Points (High Path)" })
TabStealer:Button({
    Title = "Save Point 1",
    Callback = function()
        local hrp = getHRP()
        if hrp then
            savedPoint1 = hrp.CFrame
            notify("Points", "Point 1 saved")
        end
    end
})
TabStealer:Button({
    Title = "Go to Point 1",
    Callback = function()
        if savedPoint1 then
            waveTween(savedPoint1, 4.5, 8, 4) 
        else
            notify("Points", "No Point 1 saved")
        end
    end
})
TabStealer:Button({
    Title = "Save Point 2",
    Callback = function()
        local hrp = getHRP()
        if hrp then
            savedPoint2 = hrp.CFrame
            notify("Points", "Point 2 saved")
        end
    end
})
TabStealer:Button({
    Title = "Go to Point 2",
    Callback = function()
        if savedPoint2 then
            waveTween(savedPoint2, 4.5, 8, 4)
        else
            notify("Points", "No Point 2 saved")
        end
    end
})

TabStealer:Section({ Title = "Auto Steal" })
TabStealer:Toggle({
    Title = "Auto Steal (return to base)",
    Value = false,
    Callback = function(state)
        autoStealEnabled = state
        if state then task.spawn(autoStealLoop) end
    end
})

TabStealer:Section({ Title = "Piggy Farm" })
TabStealer:Toggle({
    Title = "AutoFarm Piggy",
    Value = false,
    Callback = function(state)
        autoPiggyEnabled = state
        if state then
            notify("PiggyFarm", "AutoFarm Piggy activado")
            task.spawn(autoPiggyLoop)
        else
            notify("PiggyFarm", "AutoFarm Piggy desactivado")
        end
    end
})

-- ========== DUELS ==========
TabDuels:Section({ Title = "Base" })
TabDuels:Button({
    Title = "TP to my Base",
    Callback = TeleportToBase
})

TabDuels:Section({ Title = "Auto Steal" })
TabDuels:Toggle({
    Title = "Auto Steal (return to base)",
    Value = false,
    Callback = function(state)
        autoStealEnabled = state
        if state then task.spawn(autoStealLoop) end
    end
})

-- ========== PLAYERS ==========
TabPlayers:Section({ Title = "My Character" })
TabPlayers:Slider({
    Title = "WalkSpeed",
    Value = { Min = 16, Max = 200, Default = 16 },
    Step = 1,
    Callback = function(value)
        local hum = getHumanoid()
        if hum then hum.WalkSpeed = value end
    end
})
TabPlayers:Slider({
    Title = "Jump Power",
    Value = { Min = 50, Max = 300, Default = 50 },
    Step = 5,
    Callback = function(value)
        local hum = getHumanoid()
        if hum then hum.JumpPower = value end
    end
})
TabPlayers:Slider({
    Title = "Jump Height",
    Value = { Min = 7, Max = 100, Default = 7 },
    Step = 1,
    Callback = function(value)
        local hum = getHumanoid()
        if hum then hum.JumpHeight = value end
    end
})
TabPlayers:Toggle({
    Title = "Noclip",
    Value = false,
    Callback = function(state)
        setNoclip(state)
    end
})

TabPlayers:Section({ Title = "External Players" })
local PlayerDropdown = TabPlayers:Dropdown({
    Title = "Select Player",
    Values = getPlayerList(),
    Value = "",
    Callback = function(option)
        selectedPlayer = Players:FindFirstChild(tostring(option))
    end
})
TabPlayers:Button({
    Title = "Refresh Player List",
    Callback = function()
        PlayerDropdown:Refresh(getPlayerList())
        notify("Players", "List updated!")
    end
})
TabPlayers:Button({
    Title = "TP Behind Selected Player",
    Callback = function()
        if selectedPlayer then
            TPBehindPlayer(selectedPlayer)
        else
            notify("Players", "Select a player first!")
        end
    end
})

-- ========== UTILS ==========
TabUtils:Section({ Title = "Combat" })
TabUtils:Toggle({
    Title = "Auto Break",
    Value = false,
    Callback = function(state)
        autoRomperEnabled = state
        if state then task.spawn(autoRomperLoop) end
    end
})

TabUtils:Section({ Title = "Hitbox" })
TabUtils:Slider({
    Title = "Hitbox Size",
    Value = { Min = 4, Max = 30, Default = 10 },
    Step = 1,
    Callback = function(value)
        hitboxSize = value
        applyHitbox()
    end
})
TabUtils:Button({
    Title = "Apply Hitbox",
    Callback = function()
        applyHitbox()
        notify("Hitbox", "Hitbox applied: " .. hitboxSize)
    end
})

TabUtils:Section({ Title = "Movement" })
TabUtils:Toggle({
    Title = "Shift Lock",
    Value = false,
    Callback = function(state)
        setShiftLock(state)
    end
})

-- ==================== FINAL ====================
task.defer(function()
    task.wait(0.6)
    local hrp = getHRP()
    if hrp then spawnPoint = hrp.CFrame end
end)

player.CharacterAdded:Connect(function(char)
    character = char
    humanoidRootPart = char:WaitForChild("HumanoidRootPart")
    if noclipEnabled then setNoclip(true) end
    if shiftLockEnabled then setShiftLock(true) end
    task.wait(0.5)
    applyHitbox()
end)

notify("Script Loaded", "WindUI listo!", 4)
