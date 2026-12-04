local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local OrionLib = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/ionlyusegithubformcmods/1-Line-Scripts/main/Mobile%20Friendly%20Orion"
))()

local Window = OrionLib:MakeWindow({
    Name = "Script Hub | By: Zeroz506",
    HidePremium = true,
    IntroEnabled = false,
    SaveConfig = false,
    ConfigFolder = "ZerozHub"
})

local TabESP = Window:MakeTab({
    Name = "ESP",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

local TabPJ = Window:MakeTab({
    Name = "PJ",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

local TabTP = Window:MakeTab({
    Name = "TP",
    Icon = "rbxassetid://4483345998",
    PremiumOnly = false
})

local ESP = {
    Enabled = false,
    Boxes = true,
    Names = true,
    Health = true,
    HiderHunterMode = false
}

local NoClip = false
local SpeedEnabled = false
local CurrentSpeed = 16

local selectedPlayer = nil
local drawings = {}

local function getCharacter()
    return LocalPlayer.Character
end

local function getHumanoid()
    local char = getCharacter()
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function applySpeed()
    local hum = getHumanoid()
    if hum then
        hum.WalkSpeed = SpeedEnabled and CurrentSpeed or 16
    end
end

local function applyNoClip()
    local char = getCharacter()
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = not NoClip
        end
    end
end

TabPJ:AddToggle({
    Name = "NoClip",
    Default = false,
    Callback = function(value)
        NoClip = value
        applyNoClip()
    end
})

TabPJ:AddToggle({
    Name = "Speed",
    Default = false,
    Callback = function(value)
        SpeedEnabled = value
        applySpeed()
    end
})

TabPJ:AddSlider({
    Name = "Velocidad",
    Min = 16,
    Max = 28,
    Default = 16,
    Increment = 1,
    Callback = function(value)
        CurrentSpeed = value
        if SpeedEnabled then
            applySpeed()
        end
    end
})

TabESP:AddToggle({
    Name = "Activar ESP",
    Default = false,
    Callback = function(value)
        ESP.Enabled = value
    end
})

TabESP:AddToggle({
    Name = "Hider / Hunter / Sheriff",
    Default = false,
    Callback = function(value)
        ESP.HiderHunterMode = value
    end
})

local function hasPart(player, names)
    local function check(name)
        if not name then return false end
        name = tostring(name):lower()
        for _, n in ipairs(names) do
            if name:find(n:lower()) then
                return true
            end
        end
        return false
    end

    local backpack = player:FindFirstChild("Backpack")
    if backpack then
        for _, v in ipairs(backpack:GetDescendants()) do
            if check(v.Name) then return true end
        end
    end

    local char = player.Character
    if char then
        for _, v in ipairs(char:GetDescendants()) do
            if check(v.Name) then return true end
        end
    end

    return false
end

local function getRole(player)
    if hasPart(player, {"FusilAPompe", "fusilapompe", "fusil"}) then
        return "Sheriff"
    elseif hasPart(player, {"batalle", "batte", "battle", "bat"}) then
        return "Hunter"
    else
        return "Hider"
    end
end

local function removeESP(player)
    local data = drawings[player]
    if not data then return end
    for _, object in pairs(data) do
        pcall(function()
            object:Remove()
        end)
    end
    drawings[player] = nil
end

local function createESP(player)
    if player == LocalPlayer then return end
    if not Drawing then return end
    removeESP(player)

    local box = Drawing.new("Square")
    box.Thickness = 1.5
    box.Filled = false
    box.Visible = false

    local name = Drawing.new("Text")
    name.Size = 13
    name.Center = true
    name.Outline = true
    name.Visible = false

    local health = Drawing.new("Line")
    health.Thickness = 2
    health.Visible = false

    drawings[player] = {
        Box = box,
        Name = name,
        Health = health
    }
end

local function updateESP()
    for player, data in pairs(drawings) do
        local char = player.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local root = char and char:FindFirstChild("HumanoidRootPart")

        if ESP.Enabled and char and hum and root and hum.Health > 0 then
            local pos, visible = Camera:WorldToViewportPoint(root.Position)

            if visible then
                local size = char:GetExtentsSize()
                local scale = (size.Y * Camera.ViewportSize.Y) / (pos.Z * 2.4)
                local boxSize = Vector2.new(scale * 0.55, scale)
                local boxPos = Vector2.new(pos.X - boxSize.X / 2, pos.Y - boxSize.Y / 2)

                local color = Color3.fromRGB(0, 200, 255)
                local roleText = ""

                if ESP.HiderHunterMode then
                    local role = getRole(player)
                    roleText = " [" .. role .. "]"
                    if role == "Sheriff" then
                        color = Color3.fromRGB(255, 220, 0)
                    elseif role == "Hunter" then
                        color = Color3.fromRGB(255, 255, 255)
                    else
                        color = Color3.fromRGB(0, 200, 255)
                    end
                end

                data.Box.Size = boxSize
                data.Box.Position = boxPos
                data.Box.Color = color
                data.Box.Visible = ESP.Boxes

                local dist = math.floor((root.Position - Camera.CFrame.Position).Magnitude)
                data.Name.Text = player.Name .. roleText .. " [" .. dist .. "m]"
                data.Name.Position = Vector2.new(pos.X, boxPos.Y - 15)
                data.Name.Color = color
                data.Name.Visible = ESP.Names

                local percent = hum.Health / hum.MaxHealth
                data.Health.From = Vector2.new(boxPos.X - 5, boxPos.Y + boxSize.Y)
                data.Health.To = Vector2.new(boxPos.X - 5, boxPos.Y + boxSize.Y - (boxSize.Y * percent))
                data.Health.Color = percent > 0.4 and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 40, 40)
                data.Health.Visible = ESP.Health
            else
                data.Box.Visible = false
                data.Name.Visible = false
                data.Health.Visible = false
            end
        else
            data.Box.Visible = false
            data.Name.Visible = false
            data.Health.Visible = false
        end
    end
end

local function getPlayerList()
    local list = {}
    for _, player in ipairs(Players:GetPlayers()) do
        if player \~= LocalPlayer then
            table.insert(list, player.Name)
        end
    end
    return list
end

local PlayerDropdown = TabTP:AddDropdown({
    Name = "Seleccionar jugador",
    Default = "",
    Options = getPlayerList(),
    Callback = function(value)
        selectedPlayer = Players:FindFirstChild(value)
    end
})

TabTP:AddButton({
    Name = "Actualizar lista",
    Callback = function()
        PlayerDropdown:Refresh(getPlayerList(), true)
    end
})

TabTP:AddButton({
    Name = "Teletransportarse",
    Callback = function()
        if selectedPlayer and selectedPlayer.Character and selectedPlayer.Character:FindFirstChild("HumanoidRootPart") then
            if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = selectedPlayer.Character.HumanoidRootPart.CFrame + Vector3.new(0, 3, 0)
            end
        end
    end
})

for _, player in ipairs(Players:GetPlayers()) do
    createESP(player)
end

Players.PlayerAdded:Connect(createESP)
Players.PlayerRemoving:Connect(removeESP)

LocalPlayer.CharacterAdded:Connect(function()
    task.wait(0.5)
    applyNoClip()
    applySpeed()
end)

RunService.Stepped:Connect(function()
    if NoClip then
        applyNoClip()
    end
end)

RunService.RenderStepped:Connect(function()
    updateESP()
end)

OrionLib:Init()
