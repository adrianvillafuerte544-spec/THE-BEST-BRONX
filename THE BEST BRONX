-- BRONX REAPER V1 MAX - ULTIMATE EDITION 2026
-- By: xtz_adrx (Instagram)
local player = game.Players.LocalPlayer
local pgui = player:WaitForChild("PlayerGui")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

if pgui:FindFirstChild("ReaperFinal") then pgui.ReaperFinal:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ReaperFinal"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = pgui

_G.ESPColor = Color3.fromRGB(255, 0, 0)
_G.Noclip = false

----------------------------------------------------------------------
-- BOTÓN NEGRO MOVIBLE (CALAVERA)
----------------------------------------------------------------------
local OpenBtn = Instance.new("TextButton")
OpenBtn.Size = UDim2.new(0, 60, 0, 60)
OpenBtn.Position = UDim2.new(0.05, 0, 0.4, 0)
OpenBtn.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
OpenBtn.Text = "💀"
OpenBtn.TextSize = 24
OpenBtn.TextColor3 = Color3.fromRGB(0, 0, 0)
OpenBtn.Parent = ScreenGui
OpenBtn.ZIndex = 10
Instance.new("UICorner", OpenBtn).CornerRadius = UDim.new(1, 0)
local BordeBtn = Instance.new("UIStroke", OpenBtn)
BordeBtn.Color = Color3.fromRGB(0, 0, 0)
BordeBtn.Thickness = 2

local function makeDraggable(frame, handle)
    local dragToggle, dragStart, startPos
    local target = handle or frame
    target.InputBegan:Connect(function(input)
        if (input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch) then
            dragToggle = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if dragToggle and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    UIS.InputEnded:Connect(function(input) dragToggle = false end)
end
makeDraggable(OpenBtn)

----------------------------------------------------------------------
-- VENTANA DEL MENÚ (DISEÑO ORIGINAL)
----------------------------------------------------------------------
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 210, 0, 320)
MainFrame.Position = UDim2.new(0.5, -105, 0.4, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 12)
local BordeMenu = Instance.new("UIStroke", MainFrame)
BordeMenu.Color = Color3.fromRGB(255, 0, 0)

local Header = Instance.new("Frame", MainFrame)
Header.Size = UDim2.new(1, 0, 0, 50)
Header.BackgroundTransparency = 1

local Title = Instance.new("TextLabel", Header)
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "THE BEST OF BRONX"
Title.TextColor3 = Color3.fromRGB(255, 0, 0)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.SourceSansBold
Title.TextSize = 15

local Credits = Instance.new("TextLabel", Header)
Credits.Size = UDim2.new(1, 0, 0, 20)
Credits.Position = UDim2.new(0, 0, 0, 22)
Credits.Text = "IG and TIKTOK: xtz_adrx"
Credits.TextColor3 = Color3.fromRGB(150, 150, 150)
Credits.BackgroundTransparency = 1
Credits.Font = Enum.Font.SourceSansItalic
Credits.TextSize = 17

makeDraggable(MainFrame, Header)

local ScrollFrame = Instance.new("ScrollingFrame", MainFrame)
ScrollFrame.Size = UDim2.new(1, 0, 1, -55)
ScrollFrame.Position = UDim2.new(0, 0, 0, 55)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.CanvasSize = UDim2.new(0, 0, 2.0, 0)
ScrollFrame.ScrollBarThickness = 3
ScrollFrame.ScrollBarImageColor3 = Color3.fromRGB(255, 0, 0)

local layout = Instance.new("UIListLayout", ScrollFrame)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.Padding = UDim.new(0, 10)

OpenBtn.MouseButton1Click:Connect(function() MainFrame.Visible = not MainFrame.Visible end)

----------------------------------------------------------------------
-- BOTONES
----------------------------------------------------------------------
local HBInput = Instance.new("TextBox", ScrollFrame)
HBInput.Size = UDim2.new(0.85, 0, 0, 35)
HBInput.Text = "15"
HBInput.PlaceholderText = "Hitbox Size"
HBInput.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
HBInput.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", HBInput)

local function CreateBtn(txt, color)
    local btn = Instance.new("TextButton", ScrollFrame)
    btn.Size = UDim2.new(0.85, 0, 0, 38)
    btn.Text = txt
    btn.BackgroundColor3 = color
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Font = Enum.Font.SourceSansBold
    Instance.new("UICorner", btn)
    return btn
end

local HitboxBtn = CreateBtn("HITBOX: OFF", Color3.fromRGB(40, 0, 0))
local ESPBtn = CreateBtn("ESP: OFF", Color3.fromRGB(40, 0, 0))
local HealtBtn = CreateBtn("HEALT: OFF", Color3.fromRGB(40, 0, 0))
local ColorBox = CreateBtn("CHANGE COLOR", _G.ESPColor)
local SpeedUpBtn = CreateBtn("SPEED +", Color3.fromRGB(25, 25, 25))
local SpeedDownBtn = CreateBtn("SPEED -", Color3.fromRGB(25, 25, 25))

----------------------------------------------------------------------
-- RESTO DE FUNCIONES (HITBOX, ESP, VELOCIDAD)
----------------------------------------------------------------------

ColorBox.MouseButton1Click:Connect(function()
    if _G.ESPColor == Color3.fromRGB(255, 0, 0) then _G.ESPColor = Color3.fromRGB(0, 255, 0)
    elseif _G.ESPColor == Color3.fromRGB(0, 255, 0) then _G.ESPColor = Color3.fromRGB(0, 100, 255)
    else _G.ESPColor = Color3.fromRGB(255, 0, 0) end
    ColorBox.BackgroundColor3 = _G.ESPColor
end)

_G.HActive = false
HitboxBtn.MouseButton1Click:Connect(function()
    _G.HActive = not _G.HActive
    HitboxBtn.Text = _G.HActive and "HITBOX: ON" or "HITBOX: OFF"
    HitboxBtn.BackgroundColor3 = _G.HActive and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(40, 0, 0)
    
    if not _G.HActive then
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character and p.Character:FindFirstChild("Head") then
                p.Character.Head.Size = Vector3.new(1.2, 1.2, 1.2)
                p.Character.Head.Transparency = 0
            end
        end
    end
end)

task.spawn(function()
    while task.wait(0.5) do
        if _G.HActive then
            local s = tonumber(HBInput.Text) or 15
            for _, p in pairs(game.Players:GetPlayers()) do
                if p ~= player and p.Character and p.Character:FindFirstChild("Head") then
                    local h = p.Character.Head
                    h.Size = Vector3.new(s, s, s)
                    h.Transparency = 0.7
                  h.CanCollide = false
                   h.Massless = true
                end
            end
        end
    end
end)

_G.EActive = false
ESPBtn.MouseButton1Click:Connect(function()
    _G.EActive = not _G.EActive
    ESPBtn.Text = _G.EActive and "ESP: ON" or "ESP: OFF"
    ESPBtn.BackgroundColor3 = _G.EActive and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(40, 0, 0)
end)

task.spawn(function()
    while task.wait(0.5) do
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= player and p.Character then
                local hl = p.Character:FindFirstChild("ReaperESP")
                if _G.EActive then
                    if not hl then
                        hl = Instance.new("Highlight", p.Character)
                        hl.Name = "ReaperESP"
                    end
                    hl.FillColor = _G.ESPColor
                elseif hl then hl:Destroy() end
            end
        end
    end
end)

-- LÓGICA HEALT (VIDA)
HealtBtn.MouseButton1Click:Connect(function()
    _G.HHealthActive = not _G.HHealthActive
    HealtBtn.Text = _G.HHealthActive and "HEALT: ON" or "HEALT: OFF"
    HealtBtn.BackgroundColor3 = _G.HHealthActive and Color3.fromRGB(200, 0, 0) or Color3.fromRGB(40, 0, 0)
end)

local function UpdateHealthESP()
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= player and p.Character and p.Character:FindFirstChild("Humanoid") and p.Character:FindFirstChild("Head") then
            local head = p.Character.Head
            local hum = p.Character.Humanoid

            local bill = head:FindFirstChild("HealthESP")
            if not bill then
                bill = Instance.new("BillboardGui")
                bill.Name = "HealthESP"
                bill.Adornee = head
                bill.Size = UDim2.new(0, 60, 0, 20)
                bill.StudsOffset = Vector3.new(0, 2, 0)
                bill.AlwaysOnTop = true
                bill.Parent = head

                local label = Instance.new("TextLabel")
                label.Size = UDim2.new(1, 0, 1, 0)
                label.BackgroundTransparency = 1
                label.TextColor3 = Color3.fromRGB(83,255,25)
                label.Font = Enum.Font.SourceSansBold
                label.TextScaled = true
                label.Parent = bill
            end

            local label = bill:FindFirstChildOfClass("TextLabel")
            if label then
                label.Text = "❤️ "..math.floor(hum.Health).."/"..math.floor(hum.MaxHealth)
            end
        end
    end
end

task.spawn(function()
    while task.wait(0.5) do
        if _G.HHealthActive then
            UpdateHealthESP()
        else
            for _, p in pairs(game.Players:GetPlayers()) do
                if p.Character and p.Character:FindFirstChild("Head") then
                    local bill = p.Character.Head:FindFirstChild("HealthESP")
                    if bill then bill:Destroy() end
                end
            end
        end
    end
end)

SpeedUpBtn.MouseButton1Click:Connect(function()
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = player.Character.Humanoid.WalkSpeed + 10
    end
end)

SpeedDownBtn.MouseButton1Click:Connect(function()
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = math.max(0, player.Character.Humanoid.WalkSpeed - 10)
    end
end)
