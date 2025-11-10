-- === Servicios ===
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- === Variables de control ===
local ESPEnabled = true
local BodyESPEnabled = false
local NormalESPEnabled = false
local NoclipEnabled = false

-- === Carpetas para organización ===
local LineFolder = Instance.new("Folder", game.CoreGui)
LineFolder.Name = "ESP_Lines"
local BodyFolder = Instance.new("Folder", game.CoreGui)
BodyFolder.Name = "ESP_Body"

-- === Tablas de datos ===
local lines = {}
local boxes = {}
local espData = {}
local noclipOriginal = {}

-- === Funciones ESP ===
local function createLine(player)
    local success, line = pcall(function()
        local l = Drawing.new("Line")
        l.Color = player.TeamColor.Color
        l.Thickness = 2
        l.Transparency = 1
        l.Visible = true
        return l
    end)
    return success and line or nil
end

local function createBox(player)
    local box = {}
    for i = 1, 4 do
        local success, l = pcall(function()
            local line = Drawing.new("Line")
            line.Color = player.TeamColor.Color
            line.Thickness = 2
            line.Transparency = 1
            line.Visible = true
            return line
        end)
        if success then box[i] = l end
    end
    return box
end

local function updatePlayers()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            if not lines[player] then lines[player] = createLine(player) end
            if not boxes[player] then boxes[player] = createBox(player) end
        end
    end
end

-- Boxes adaptativos según distancia
local function drawBox(player)
    if not player.Character or not player.Character:FindFirstChild("HumanoidRootPart") then return end
    local hrp = player.Character.HumanoidRootPart
    local pos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
    if not onScreen then
        for _, l in pairs(boxes[player] or {}) do l.Visible = false end
        return
    end
    local distance = (LocalPlayer.Character.HumanoidRootPart.Position - hrp.Position).Magnitude
    local scale = math.clamp(1000 / distance, 20, 80)
    local sizeX, sizeY = scale * 0.66, scale
    local cx, cy = pos.X, pos.Y
    local topLeft = Vector2.new(cx - sizeX/2, cy - sizeY/2)
    local topRight = Vector2.new(cx + sizeX/2, cy - sizeY/2)
    local bottomLeft = Vector2.new(cx - sizeX/2, cy + sizeY/2)
    local bottomRight = Vector2.new(cx + sizeX/2, cy + sizeY/2)
    local box = boxes[player]
    if box then
        box[1].From, box[1].To = topLeft, topRight
        box[2].From, box[2].To = topRight, bottomRight
        box[3].From, box[3].To = bottomRight, bottomLeft
        box[4].From, box[4].To = bottomLeft, topLeft
        for _, l in pairs(box) do
            l.Color = player.TeamColor.Color
            l.Visible = true
        end
    end
end

local function createHighlight(character, player)
    if character:FindFirstChild("ESP_Highlight") then return end
    local highlight = Instance.new("Highlight")
    highlight.Name = "ESP_Highlight"
    highlight.Adornee = character
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.FillTransparency = 0.3
    highlight.OutlineTransparency = 0
    highlight.OutlineColor = player.TeamColor.Color:lerp(Color3.new(1,1,1),0.5)
    highlight.FillColor = player.TeamColor.Color
    highlight.Parent = character
    player:GetPropertyChangedSignal("TeamColor"):Connect(function()
        highlight.FillColor = player.TeamColor.Color
        highlight.OutlineColor = player.TeamColor.Color:lerp(Color3.new(1,1,1),0.5)
    end)
    return highlight
end

local function createNameBillboard(character, username, teamColor)
    local head = character:FindFirstChild("Head") or character:FindFirstChild("HumanoidRootPart")
    if not head then return nil end
    local billboard = Instance.new("BillboardGui")
    billboard.Name = "ESP_NameGui"
    billboard.Adornee = head
    billboard.Size = UDim2.new(0,150,0,20)
    billboard.StudsOffset = Vector3.new(0,2.4,0)
    billboard.AlwaysOnTop = true
    billboard.Parent = head
    local label = Instance.new("TextLabel")
    label.Name = "ESP_NameLabel"
    label.Size = UDim2.new(1,0,1,0)
    label.BackgroundTransparency = 1
    label.Text = username
    label.TextColor3 = teamColor or Color3.new(1,1,1)
    label.TextStrokeTransparency = 0
    label.Font = Enum.Font.SourceSans
    label.TextSize = 12
    label.Parent = billboard
    return billboard
end

local function enableForCharacter(character, player)
    if espData[character] then return end
    if not character or not character.Parent then return end
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return end
    local highlight = createHighlight(character, player)
    local billboard = createNameBillboard(character, player.Name, player.TeamColor.Color)
    espData[character] = {highlight = highlight, billboard = billboard}
end

local function disableForCharacter(character)
    local data = espData[character]
    if not data then return end
    if data.highlight then data.highlight:Destroy() end
    if data.billboard then data.billboard:Destroy() end
    espData[character] = nil
end

local function enableAllNormalESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Character and player ~= LocalPlayer then
            enableForCharacter(player.Character, player)
        end
    end
end

local function disableAllNormalESP()
    for character, _ in pairs(espData) do
        disableForCharacter(character)
    end
end

-- === RenderStepped para ESP ===
RunService.RenderStepped:Connect(function()
    updatePlayers()
    for player, line in pairs(lines) do
        if ESPEnabled then
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local pos, onScreen = Camera:WorldToViewportPoint(player.Character.HumanoidRootPart.Position)
                if onScreen then
                    line.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
                    line.To = Vector2.new(pos.X,pos.Y)
                    line.Color = player.TeamColor.Color
                    line.Visible = true
                else line.Visible = false end
            else line.Visible = false end
        else line.Visible = false end

        if BodyESPEnabled then drawBox(player)
        else
            for _, l in pairs(boxes[player] or {}) do l.Visible = false end
        end
    end

    if NormalESPEnabled then enableAllNormalESP()
    else disableAllNormalESP() end
end)

-- === PlayerAdded/Removing ===
Players.PlayerRemoving:Connect(function(player)
    if lines[player] then lines[player]:Remove() lines[player] = nil end
    for _, l in pairs(boxes[player] or {}) do l:Remove() end
    boxes[player] = nil
end)

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        character:WaitForChild("HumanoidRootPart",5)
        if NormalESPEnabled then enableForCharacter(character, player) end
    end)
end)

-- === Noclip seguro mejorado ===
local noclipOriginal = {} -- almacena solo una vez los valores originales

local function enableNoclip()
    local character = LocalPlayer.Character
    if not character then return end
    for _, part in pairs(character:GetDescendants()) do
        if part:IsA("BasePart") and part.CanCollide then
            noclipOriginal[part] = true
            part.CanCollide = false
        end
    end
end

local function disableNoclip()
    local character = LocalPlayer.Character
    if not character then return end
    for part, original in pairs(noclipOriginal) do
        if part and part:IsA("BasePart") then
            part.CanCollide = original
        end
    end
    noclipOriginal = {} -- limpiar para la próxima vez
end

-- Conexión a Stepped
RunService.Stepped:Connect(function()
    if NoclipEnabled then
        enableNoclip()
    else
        disableNoclip()
    end
end)

-- === GUI ===
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local FrameGUI = Instance.new("Frame", ScreenGui)
FrameGUI.Size = UDim2.new(0,220,0,250)
FrameGUI.Position = UDim2.new(0,-250,0,50)
FrameGUI.BackgroundColor3 = Color3.fromRGB(50,50,80)
FrameGUI.BorderSizePixel = 0
Instance.new("UICorner", FrameGUI).CornerRadius = UDim.new(0,12)

local TitleGUI = Instance.new("TextLabel", FrameGUI)
TitleGUI.Size = UDim2.new(1,0,0,30)
TitleGUI.Position = UDim2.new(0,0,0,0)
TitleGUI.Text = "ESP DE MISA👻"
TitleGUI.TextColor3 = Color3.fromRGB(255,255,255)
TitleGUI.BackgroundTransparency = 1
TitleGUI.Font = Enum.Font.GothamBold
TitleGUI.TextScaled = true

-- Función para crear botones
local function createButtonGUI(text, y)
    local btn = Instance.new("TextButton", FrameGUI)
    btn.Size = UDim2.new(1,-20,0,40)
    btn.Position = UDim2.new(0,10,0,y)
    btn.Text = text
    btn.BackgroundColor3 = Color3.fromRGB(80,80,120)
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.Font = Enum.Font.GothamBold
    btn.TextScaled = true
    btn.AutoButtonColor = false
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,10)
    return btn
end

local BtnESPLine = createButtonGUI("ESP Líneas: ON", 40)
local BtnESPBox = createButtonGUI("ESP Box: OFF", 90)
local BtnESPNormal = createButtonGUI("ESP Normal: OFF", 140)
local BtnNoclip = createButtonGUI("Noclip: OFF", 190)

-- Toggle lateral
local ToggleBtn = Instance.new("TextButton", ScreenGui)
ToggleBtn.Size = UDim2.new(0,40,0,100)
ToggleBtn.Position = UDim2.new(0,0,0,50)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(60,60,100)
ToggleBtn.Text = ">"
ToggleBtn.TextColor3 = Color3.fromRGB(255,255,255)
ToggleBtn.Font = Enum.Font.GothamBold
ToggleBtn.TextScaled = true
Instance.new("UICorner", ToggleBtn).CornerRadius = UDim.new(0,8)

local guiOpen = false
ToggleBtn.MouseButton1Click:Connect(function()
    if guiOpen then
        TweenService:Create(FrameGUI, TweenInfo.new(0.4, Enum.EasingStyle.Quint), {Position=UDim2.new(0,-250,0,50)}):Play()
        ToggleBtn.Text = ">"
        guiOpen = false
    else
        TweenService:Create(FrameGUI, TweenInfo.new(0.4, Enum.EasingStyle.Quint), {Position=UDim2.new(0,20,0,50)}):Play()
        ToggleBtn.Text = "<"
        guiOpen = true
    end
end)

-- Botones funcionales
BtnESPLine.MouseButton1Click:Connect(function()
    ESPEnabled = not ESPEnabled
    BtnESPLine.Text = ESPEnabled and "ESP Líneas: ON" or "ESP Líneas: OFF"
end)

BtnESPBox.MouseButton1Click:Connect(function()
    BodyESPEnabled = not BodyESPEnabled
    BtnESPBox.Text = BodyESPEnabled and "ESP Box: ON" or "ESP Box: OFF"
end)

BtnESPNormal.MouseButton1Click:Connect(function()
    NormalESPEnabled = not NormalESPEnabled
    BtnESPNormal.Text = NormalESPEnabled and "ESP Normal: ON" or "ESP Normal: OFF"
end)

BtnNoclip.MouseButton1Click:Connect(function()
    NoclipEnabled = not NoclipEnabled
    BtnNoclip.Text = NoclipEnabled and "Noclip: ON" or "Noclip: OFF"
end)
