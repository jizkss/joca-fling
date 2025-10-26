-- Touch Fling by Joca Hub
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Header = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local ToggleButton = Instance.new("TextButton")
local Footer = Instance.new("Frame")
local StatusLabel = Instance.new("TextLabel")

-- Cores do tema Joca Hub
local theme = {
    background = Color3.fromRGB(20, 25, 35),
    header = Color3.fromRGB(30, 40, 55),
    accent = Color3.fromRGB(0, 150, 255),
    accentLight = Color3.fromRGB(100, 200, 255),
    text = Color3.fromRGB(240, 240, 240),
    secondary = Color3.fromRGB(40, 50, 65),
    button = Color3.fromRGB(0, 120, 215),
    buttonHover = Color3.fromRGB(0, 100, 190),
    success = Color3.fromRGB(80, 200, 120),
    danger = Color3.fromRGB(220, 80, 80)
}

--Properties:
ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.ResetOnSpawn = false

-- MAIN FRAME
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = theme.background
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.388539821, 0, 0.427821517, 0)
MainFrame.Size = UDim2.new(0, 180, 0, 140)

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Thickness = 2
MainStroke.Color = theme.accent
MainStroke.Parent = MainFrame

-- HEADER
Header.Parent = MainFrame
Header.BackgroundColor3 = theme.header
Header.BorderSizePixel = 0
Header.Size = UDim2.new(0, 180, 0, 35)

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 12, 0, 0)
HeaderCorner.Parent = Header

local HeaderGradient = Instance.new("UIGradient")
HeaderGradient.Rotation = 90
HeaderGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, theme.header),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(25, 35, 45))
})
HeaderGradient.Parent = Header

-- Logo
local logoFrame = Instance.new("Frame")
logoFrame.Parent = Header
logoFrame.Size = UDim2.new(0, 26, 0, 26)
logoFrame.Position = UDim2.new(0, 8, 0, 4)
logoFrame.BackgroundColor3 = theme.accent
logoFrame.BorderSizePixel = 0

local logoCorner = Instance.new("UICorner")
logoCorner.CornerRadius = UDim.new(0, 6)
logoCorner.Parent = logoFrame

local logoLabel = Instance.new("TextLabel")
logoLabel.Parent = logoFrame
logoLabel.Size = UDim2.new(1, 0, 1, 0)
logoLabel.Text = "🐟"
logoLabel.Font = Enum.Font.GothamBold
logoLabel.TextSize = 14
logoLabel.TextColor3 = theme.text
logoLabel.BackgroundTransparency = 1

-- Título
Title.Parent = Header
Title.BackgroundTransparency = 1
Title.Position = UDim2.new(0, 40, 0, 0)
Title.Size = UDim2.new(1, -40, 1, 0)
Title.Font = Enum.Font.GothamBold
Title.Text = "TOUCH FLING"
Title.TextColor3 = theme.text
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left

local subtitle = Instance.new("TextLabel")
subtitle.Parent = Header
subtitle.BackgroundTransparency = 1
subtitle.Size = UDim2.new(1, -40, 0, 12)
subtitle.Position = UDim2.new(0, 40, 0, 18)
subtitle.Font = Enum.Font.Gotham
subtitle.TextColor3 = theme.accentLight
subtitle.TextSize = 10
subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.Text = "by Joca Hub"

-- TOGGLE BUTTON
ToggleButton.Parent = MainFrame
ToggleButton.BackgroundColor3 = theme.button
ToggleButton.BorderSizePixel = 0
ToggleButton.Position = UDim2.new(0.1, 0, 0.35, 0)
ToggleButton.Size = UDim2.new(0, 145, 0, 45)
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.Text = "ACTIVATE"
ToggleButton.TextColor3 = theme.text
ToggleButton.TextSize = 14
ToggleButton.AutoButtonColor = false

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 8)
ToggleCorner.Parent = ToggleButton

local ToggleStroke = Instance.new("UIStroke")
ToggleStroke.Thickness = 2
ToggleStroke.Color = theme.accent
ToggleStroke.Parent = ToggleButton

local ToggleGradient = Instance.new("UIGradient")
ToggleGradient.Rotation = 90
ToggleGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, theme.button),
    ColorSequenceKeypoint.new(1, theme.buttonHover)
})
ToggleGradient.Parent = ToggleButton

-- FOOTER
Footer.Parent = MainFrame
Footer.BackgroundColor3 = theme.header
Footer.BorderSizePixel = 0
Footer.Position = UDim2.new(0, 0, 1, -25)
Footer.Size = UDim2.new(0, 180, 0, 25)

local FooterCorner = Instance.new("UICorner")
FooterCorner.CornerRadius = UDim.new(0, 0, 0, 12)
FooterCorner.Parent = Footer

StatusLabel.Parent = Footer
StatusLabel.BackgroundTransparency = 1
StatusLabel.Size = UDim2.new(1, -10, 1, 0)
StatusLabel.Position = UDim2.new(0, 5, 0, 0)
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.Text = "Inactive"
StatusLabel.TextColor3 = theme.accentLight
StatusLabel.TextSize = 11
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left

-- Efeitos de sombra
local shadow = Instance.new("ImageLabel")
shadow.Parent = MainFrame
shadow.BackgroundTransparency = 1
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.Position = UDim2.new(0, -10, 0, -10)
shadow.Image = "rbxassetid://1316045217"
shadow.ImageColor3 = Color3.new(0, 0, 0)
shadow.ImageTransparency = 0.8
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 118, 118)
shadow.ZIndex = -1

-- Scripts:
local function IIMAWH_fake_script() 
	local script = Instance.new('LocalScript', ToggleButton)

	local ReplicatedStorage = game:GetService("ReplicatedStorage")
	local RunService = game:GetService("RunService")
	local Players = game:GetService("Players")
	local TweenService = game:GetService("TweenService")
	
	local toggleButton = script.Parent
	local hiddenfling = false
	local flingThread 
	
	if not ReplicatedStorage:FindFirstChild("juisdfj0i32i0eidsuf0iok") then
		local detection = Instance.new("Decal")
		detection.Name = "juisdfj0i32i0eidsuf0iok"
		detection.Parent = ReplicatedStorage
	end
	
	local function fling()
		local lp = Players.LocalPlayer
		local c, hrp, vel, movel = nil, nil, nil, 0.1
	
		while hiddenfling do
			RunService.Heartbeat:Wait()
			c = lp.Character
			hrp = c and c:FindFirstChild("HumanoidRootPart")
	
			if hrp then
				vel = hrp.Velocity
				hrp.Velocity = vel * 10000 + Vector3.new(0, 10000, 0)
				RunService.RenderStepped:Wait()
				hrp.Velocity = vel
				RunService.Stepped:Wait()
				hrp.Velocity = vel + Vector3.new(0, movel, 0)
				movel = -movel
			end
		end
	end
	
	toggleButton.MouseEnter:Connect(function()
		if not hiddenfling then
			TweenService:Create(toggleButton, TweenInfo.new(0.2), {
				BackgroundColor3 = theme.buttonHover
			}):Play()
		end
	end)
	
	toggleButton.MouseLeave:Connect(function()
		if not hiddenfling then
			TweenService:Create(toggleButton, TweenInfo.new(0.2), {
				BackgroundColor3 = theme.button
			}):Play()
		end
	end)
	
	toggleButton.MouseButton1Click:Connect(function()
		hiddenfling = not hiddenfling
		
		if hiddenfling then
			toggleButton.Text = "DEACTIVATE"
			TweenService:Create(toggleButton, TweenInfo.new(0.3), {
				BackgroundColor3 = theme.success
			}):Play()
			StatusLabel.Text = "Active - Touch to fling"
			
			flingThread = coroutine.create(fling)
			coroutine.resume(flingThread)
		else
			toggleButton.Text = "ACTIVATE"
			TweenService:Create(toggleButton, TweenInfo.new(0.3), {
				BackgroundColor3 = theme.button
			}):Play()
			StatusLabel.Text = "Inactive"
		end
	
		if not hiddenfling then
			hiddenfling = false
		end
	end)
	
end
coroutine.wrap(IIMAWH_fake_script)()

local function QCJQJL_fake_script() 
	local script = Instance.new('LocalScript', MainFrame)

	script.Parent.Active = true
	script.Parent.Draggable = true
	
	local UIS = game:GetService("UserInputService")
	local dragging = false
	
	script.Parent.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			script.Parent.BackgroundTransparency = 0.1
		end
	end)
	
	script.Parent.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
			script.Parent.BackgroundTransparency = 0
		end
	end)
end
coroutine.wrap(QCJQJL_fake_script)()
