local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local myName = player.Name

local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

local Window = WindUI:CreateWindow({
    Title = "Duels + AutoFarm",
    Author = "Clean Version",
    Folder = "DuelsAutoFarm",
    Theme = "Dark",
    Size = UDim2.fromOffset(560, 460),
    Transparent = true,
    Resizable = true,
})

local BEST_ITEM, BEST_VALUE, BEST_PROMPT = nil, -math.huge, nil
local savedPoint1, savedPoint2 = nil, nil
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

local function getHRP()
    return player.Character and player.Character:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid()
    return player.Character and player.Character:FindFirstChildOfClass("Humanoid")
end

local function notify(title, content)
    pcall(function()
        WindUI:Notify({ Title = title, Content = content, Duration = 3 })
    end)
end

local function forceTP(cf)
    local hrp = getHRP()
    if hrp then hrp.CFrame = cf end
end

local function waveTween(targetCF, duration)
    duration = duration or 3.4
    local hrp = getHRP()
    if not hrp or not targetCF then return end

    local startPos = hrp.Position
    local endPos = targetCF.Position
    local height = 14

    local points = {
        CFrame.new(startPos + Vector3.new(0, height, 0)),
        CFrame.new(startPos:Lerp(endPos, 0.35) + Vector3.new(0, height * 0.4, 0)),
        CFrame.new(startPos:Lerp(endPos, 0.65) + Vector3.new(0, height * 0.85, 0)),
        CFrame.new(endPos + Vector3.new(0, height * 0.3, 0)),
        targetCF
    }

    for _, cf in ipairs(points) do
        local t = TweenService:Create(hrp, TweenInfo.new(duration / #points, Enum.EasingStyle.Sine), {CFrame = cf})
        t:Play()
        t.Completed:Wait()
    end
end

local function isMyPlot(plot)
    if not plot then return false end
    local owner = plot:FindFirstChild("Owner")
    if not owner then return false end
    local val = owner.Value
    if typeof(val) == "Instance" and val:IsA("Player") then
        return val.Name == myName
    end
    return tostring(val) == myName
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

local function getPlotParts(plot)
    local parts = {}
    if not plot then return parts end
    for _, obj in ipairs(plot:GetDescendants()) do
        if obj:IsA("BasePart") and obj.Name \~= "Owner" then
            table.insert(parts, obj)
        end
    end
    return parts
end

local function getCashPerSecond(item)
    local attr = item:GetAttribute("CashPerSecond")
    if typeof(attr) == "number" then return attr end
    local val = item:FindFirstChild("CashPerSecond")
    if val and val:IsA("ValueBase") then return val.Value end
    return nil
end

local function findStealPrompt(stand)
    for _, v in ipairs(stand:GetDescendants()) do
        if v:IsA("ProximityPrompt") then
            local name = string.lower(v.Name)
            if name:find("steal") or name:find("rob") then
                return v
            end
        end
    end
    return nil
end

local function findBestItem()
    BEST_ITEM, BEST_VALUE, BEST_PROMPT = nil, -math.huge, nil
    for i = 1, 6 do
        local plot = Workspace:FindFirstChild("Plot" .. i)
        if plot and not isMyPlot(plot) then
            for _, child in ipairs(plot:GetChildren()) do
                if child.Name:match("^Stand%d+$") then
                    local displayed = child:FindFirstChild("DisplayedItems")
                    if displayed then
                        for _, item in ipairs(displayed:GetChildren()) do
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
    if not prompt then return end
    pcall(function()
        prompt:InputHoldBegin()
        task.wait(0.45)
        prompt:InputHoldEnd()
    end)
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
            if char then
                for _, part in ipairs(char:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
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
            local hrp = getHRP()
            if hrp then
                local look = Workspace.CurrentCamera.CFrame.LookVector
                local flat = Vector3.new(look.X, 0, look.Z)
                if flat.Magnitude > 0.1 then
                    hrp.CFrame = CFrame.new(hrp.Position, hrp.Position + flat.Unit)
                end
            end
        end)
    else
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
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
                part.Transparency = 0.6
                part.CanCollide = false
            end
        end
    end
end

local function TeleportToBase()
    local name, plot = FindMyPlot()
    if not plot then
        notify("Base", "No se encontró tu plot")
        return
    end

    local parts = getPlotParts(plot)
    if #parts > 0 then
        local randomPart = parts[math.random(1, #parts)]
        waveTween(randomPart.CFrame * CFrame.new(0, 4, 0), 3.3)
    else
        waveTween(plot:GetPivot() + Vector3.new(0, 5, 0), 3.3)
    end
    notify("Base", "Llegaste a " .. name)
end

local function doSteal(returnToBase)
    findBestItem()
    if not BEST_ITEM then
        notify("Stealer", "No hay items")
        return
    end

    local target = BEST_ITEM:IsA("BasePart") and BEST_ITEM or BEST_ITEM:FindFirstChildWhichIsA("BasePart")
    if target then
        waveTween(target.CFrame + Vector3.new(0, -2, 0), 3.2)
        if BEST_PROMPT then firePrompt(BEST_PROMPT) end
        task.wait(4)
        if returnToBase then
            TeleportToBase()
        end
    end
end

local function autoStealLoop()
    while autoStealEnabled do
        if not isBusy then
            isBusy = true
            pcall(function() doSteal(true) end)
            isBusy = false
        end
        task.wait(2.6)
    end
end

local function autoRomperLoop()
    while autoRomperEnabled do
        if vaultRemote then
            pcall(function() vaultRemote:FireServer("Hit") end)
        end
        task.wait(0.14)
    end
end

local function doAutoPiggy()
    local folder = Workspace:FindFirstChild("PiggyBanks")
    if not folder then return end

    for _, piggy in ipairs(folder:GetChildren()) do
        if not autoPiggyEnabled then break end
        local part = piggy:IsA("BasePart") and piggy or piggy:FindFirstChildWhichIsA("BasePart")
        if part then
            waveTween(part.CFrame + Vector3.new(0, 3, 0), 2.2)
            task.wait(0.3)
            for i = 1, 6 do
                if not autoPiggyEnabled then break end
                if piggyRemote then
                    pcall(function() piggyRemote:FireServer("Hit", piggy) end)
                end
                task.wait(0.18)
            end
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

local function TPBehindPlayer(target)
    if target and target.Character then
        local root = target.Character:FindFirstChild("HumanoidRootPart")
        if root then
            forceTP(root.CFrame * CFrame.new(0, 0, 4.5))
            notify("Players", "Detrás de " .. target.Name)
        end
    end
end

-- ==================== UI ====================
local TabStealer = Window:Tab({ Title = "Stealer", Icon = "sword" })
local TabBase = Window:Tab({ Title = "Base", Icon = "home" })
local TabPlayers = Window:Tab({ Title = "Players", Icon = "users" })
local TabUtils = Window:Tab({ Title = "Utils", Icon = "settings" })

-- Stealer
TabStealer:Section({ Title = "Best Item" })
local InfoLabel = TabStealer:Paragraph({ Title = "Status", Desc = "Buscando..." })

task.spawn(function()
    while true do
        findBestItem()
        if BEST_ITEM then
            InfoLabel:SetDesc("Best: " .. BEST_ITEM.Name .. " | " .. tostring(BEST_VALUE))
        else
            InfoLabel:SetDesc("No items")
        end
        task.wait(5)
    end
end)

TabStealer:Section({ Title = "Points" })
TabStealer:Button({
    Title = "Save Point 1",
    Callback = function()
        local hrp = getHRP()
        if hrp then
            savedPoint1 = hrp.CFrame
            notify("Points", "Point 1 guardado")
        end
    end
})
TabStealer:Button({
    Title = "Go to Point 1",
    Callback = function()
        if savedPoint1 then
            waveTween(savedPoint1)
        else
            notify("Points", "No hay Point 1")
        end
    end
})
TabStealer:Button({
    Title = "Save Point 2",
    Callback = function()
        local hrp = getHRP()
        if hrp then
            savedPoint2 = hrp.CFrame
            notify("Points", "Point 2 guardado")
        end
    end
})
TabStealer:Button({
    Title = "Go to Point 2",
    Callback = function()
        if savedPoint2 then
            waveTween(savedPoint2)
        else
            notify("Points", "No hay Point 2")
        end
    end
})

TabStealer:Section({ Title = "Auto Steal" })
TabStealer:Toggle({
    Title = "Auto Steal (return base)",
    Value = false,
    Callback = function(state)
        autoStealEnabled = state
        if state then
            task.spawn(autoStealLoop)
        end
    end
})

TabStealer:Section({ Title = "Piggy" })
TabStealer:Toggle({
    Title = "AutoFarm Piggy",
    Value = false,
    Callback = function(state)
        autoPiggyEnabled = state
        if state then
            task.spawn(autoPiggyLoop)
        end
    end
})

-- Base
TabBase:Section({ Title = "Base" })
TabBase:Button({
    Title = "TP to my Base",
    Callback = TeleportToBase
})

-- Players
TabPlayers:Section({ Title = "Character" })
TabPlayers:Slider({
    Title = "WalkSpeed",
    Value = { Min = 16, Max = 200, Default = 16 },
    Callback = function(v)
        local hum = getHumanoid()
        if hum then hum.WalkSpeed = v end
    end
})
TabPlayers:Slider({
    Title = "JumpPower",
    Value = { Min = 50, Max = 250, Default = 50 },
    Callback = function(v)
        local hum = getHumanoid()
        if hum then hum.JumpPower = v end
    end
})
TabPlayers:Toggle({
    Title = "Noclip",
    Value = false,
    Callback = setNoclip
})

TabPlayers:Section({ Title = "External Players" })
local PlayerDropdown = TabPlayers:Dropdown({
    Title = "Select Player",
    Values = {},
    Callback = function(opt)
        selectedPlayer = Players:FindFirstChild(tostring(opt))
    end
})
TabPlayers:Button({
    Title = "Refresh List",
    Callback = function()
        local list = {}
        for _, p in ipairs(Players:GetPlayers()) do
            if p \~= player then
                table.insert(list, p.Name)
            end
        end
        PlayerDropdown:Refresh(list)
    end
})
TabPlayers:Button({
    Title = "TP Behind Player",
    Callback = function()
        if selectedPlayer then
            TPBehindPlayer(selectedPlayer)
        else
            notify("Players", "Selecciona un jugador")
        end
    end
})

-- Utils
TabUtils:Section({ Title = "Combat" })
TabUtils:Toggle({
    Title = "Auto Break",
    Value = false,
    Callback = function(state)
        autoRomperEnabled = state
        if state then
            task.spawn(autoRomperLoop)
        end
    end
})

TabUtils:Section({ Title = "Hitbox" })
TabUtils:Slider({
    Title = "Hitbox Size",
    Value = { Min = 4, Max = 30, Default = 10 },
    Callback = function(v)
        hitboxSize = v
        applyHitbox()
    end
})
TabUtils:Button({
    Title = "Apply Hitbox",
    Callback = function()
        applyHitbox()
        notify("Hitbox", "Aplicado")
    end
})

TabUtils:Toggle({
    Title = "Shift Lock",
    Value = false,
    Callback = setShiftLock
})

player.CharacterAdded:Connect(function()
    if noclipEnabled then setNoclip(true) end
    if shiftLockEnabled then setShiftLock(true) end
    task.wait(0.5)
    applyHitbox()
end)

notify("Script", "Cargado correctamente ✅")
print("Script limpio cargado")
