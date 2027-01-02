--Section.BackgroundColor3 = cache.UIColor["Background 3 Color"]
--Background 1 Color
local cache = {}
--function cache
--	return cache
--end
cache.listfunction = {}
cache.listtab = {}
local DisableAnimation = game.Players.LocalPlayer.PlayerGui:FindFirstChild('TouchGui')
local gg
local IndexUIColor = {
	["Border Color"] = Color3.fromRGB(168, 128, 255),
	["Click Effect Color"] = Color3.fromRGB(230, 230, 230),
	["Setting Icon Color"] = Color3.fromRGB(230, 230, 230),
	["Logo Image"] = "rbxassetid://139680899478857",
	["Search Icon Color"] = Color3.fromRGB(255, 255, 255),
	["Search Icon Highlight Color"] = Color3.fromRGB(229, 204, 255),
	["GUI Text Color"] = Color3.fromRGB(230, 230, 230),
	["Text Color"] = Color3.fromRGB(230, 230, 230),
	["Placeholder Text Color"] = Color3.fromRGB(178, 178, 178),
	["Title Text Color"] = Color3.fromRGB(170, 85, 255),
	["Background Main Color"] = Color3.fromRGB(18, 18, 22),
	["Background 1 Color"] = Color3.fromRGB(28, 28, 34),
	["Background 1 Transparency"] = 0.1,
	["Background 2 Color"] = Color3.fromRGB(38, 38, 46),
	["Background 3 Color"] = Color3.fromRGB(48, 48, 56),
	["Background Image"] = "",
	["Page Selected Color"] = Color3.fromRGB(200, 0, 255),
	["Section Text Color"] = Color3.fromRGB(200, 0, 255),
	["Section Underline Color"] = Color3.fromRGB(200, 0, 255),
	["Toggle Border Color"] = Color3.fromRGB(200, 0, 255),
	["Toggle Checked Color"] = Color3.fromRGB(230, 230, 230),
	["Toggle Desc Color"] = Color3.fromRGB(185, 185, 185),
	["Button Color"] = Color3.fromRGB(35,35,35),
	["Label Color"] = Color3.fromRGB(35,35,35),
	["Dropdown Icon Color"] = Color3.fromRGB(230, 230, 230),
	["Dropdown Selected Color"] = Color3.fromRGB(170, 170, 255),
	["Dropdown Selected Check Color"] = Color3.fromRGB(160, 143, 255),
	["Textbox Highlight Color"] = Color3.fromRGB(170, 85, 255),
	["Box Highlight Color"] = Color3.fromRGB(170, 85, 255),
	["Slider Line Color"] = Color3.fromRGB(45, 22, 67),
	["Slider Highlight Color"] = Color3.fromRGB(179, 116, 255),
	["Tween Animation 1 Speed"] = DisableAnimation and 0 or 0.25,
	["Tween Animation 2 Speed"] = DisableAnimation and 0 or 0.5,
	["Tween Animation 3 Speed"] = DisableAnimation and 0 or 0.1,
	["Text Stroke Transparency"] = .5
}

--game.Players.LocalPlayer.PlayerGui

cache.UIColor = IndexUIColor

cache.UIToggled = false


local currcolor = {}
local Library = {};
Library.Options = {}
getgenv().Options = Library.Options
local Library_Function = {}
local TweenService = game:GetService('TweenService')
local uis = game:GetService("UserInputService")
local function bindSliderDrag(frame, button, track, minValue, maxValue, precise, setValue)
	local moved, ended, focusLost
	local function stopDragging()
		if not moved then return end
		moved:Disconnect()
		ended:Disconnect()
		focusLost:Disconnect()
		moved, ended, focusLost = nil, nil, nil
	end

	button.InputBegan:Connect(function(press)
		local isTouch = press.UserInputType == Enum.UserInputType.Touch
		if moved or (not isTouch and press.UserInputType ~= Enum.UserInputType.MouseButton1) then return end

		local lastValue
		local function update(input)
			local width = track.AbsoluteSize.X
			if width <= 0 then return end
			local ratio = math.clamp((input.Position.X - track.AbsolutePosition.X) / width, 0, 1)
			local value = minValue + (maxValue - minValue) * ratio
			if ratio > 0 and ratio < 1 then
				value = precise and math.round(value * 10) / 10 or math.floor(value)
			end
			value = math.clamp(value, minValue, maxValue)
			if value == lastValue then return end
			lastValue = value
			pcall(setValue, value)
		end

		moved = uis.InputChanged:Connect(function(input)
			if isTouch and input == press or not isTouch and input.UserInputType == Enum.UserInputType.MouseMovement then
				update(input)
			end
		end)
		ended = uis.InputEnded:Connect(function(input)
			if isTouch and input == press or not isTouch and input.UserInputType == Enum.UserInputType.MouseButton1 then
				stopDragging()
			end
		end)
		focusLost = uis.WindowFocusReleased:Connect(stopDragging)
		update(press)
	end)
	frame.Destroying:Connect(stopDragging)
end

local function setSliderFill(bar, value, minValue, maxValue)
	local ratio = maxValue > minValue and (value - minValue) / (maxValue - minValue) or 0
	bar.Size = UDim2.new(ratio, 0, 0, 6)
end

local function makeDraggable(topBarObject, object)
	local dragging = nil
	local dragInput = nil
	local dragStart = nil
	local startPosition = nil
	topBarObject.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPosition = object.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)
	topBarObject.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)
	uis.InputChanged:Connect(function(input)
		if input == dragInput and dragging then
			local delta = input.Position - dragStart
			if not djtmemay and cac then
				TweenService:Create(object, TweenInfo.new(DisableAnimation and 0 or 0.35,Enum.EasingStyle.Linear,Enum.EasingDirection.Out), {
					Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
				}):Play()
			elseif not djtmemay and not cac then
				object.Position = UDim2.new(startPosition.X.Scale, startPosition.X.Offset + delta.X, startPosition.Y.Scale, startPosition.Y.Offset + delta.Y)
			end
		end
	end)
end

Library_Function.Gui = Instance.new('ScreenGui')
Library_Function.Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.Gui.Name = 'Nousigi Hub GUI'
Library_Function.Gui.DisplayOrder = 9999
Library_Function.Gui.ResetOnSpawn = false
Library_Function.Gui.Enabled = false

cache.ReadyForGuiLoaded = false
spawn(function()
	repeat task.wait()
	until cache.ReadyForGuiLoaded
	if cache.UIToggled then
		Library_Function.Gui.Enabled = true
	end
end)


Library_Function.NotiGui = Instance.new('ScreenGui')
Library_Function.NotiGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.NotiGui.Name = 'Nousigi Hub Notification'
Library_Function.NotiGui.DisplayOrder = 2147483647
Library_Function.NotiGui.ResetOnSpawn = false
Library_Function.NotiGui.IgnoreGuiInset = true

Library_Function.HideGui = Instance.new('ScreenGui')
Library_Function.HideGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Library_Function.HideGui.Name = 'Nousigi Hub Btn'
Library_Function.HideGui.DisplayOrder = 99999
Library_Function.HideGui.ResetOnSpawn = false



local NotiContainer = Instance.new("Frame")
local NotiList = Instance.new("UIListLayout")

NotiContainer.Name = "NotiContainer"
NotiContainer.Parent = Library_Function.NotiGui
NotiContainer.AnchorPoint = Vector2.new(1, 1)
NotiContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
NotiContainer.BackgroundTransparency = 1.000
NotiContainer.Position = UDim2.new(1, -5, 1, -5)
NotiContainer.Size = UDim2.new(0, 350, 1, -10)
NotiContainer.ZIndex = 999999

NotiList.Name = "NotiList"
NotiList.Parent = NotiContainer
NotiList.SortOrder = Enum.SortOrder.LayoutOrder
NotiList.VerticalAlignment = Enum.VerticalAlignment.Bottom
NotiList.Padding = UDim.new(0, 5)


local ParentGui
pcall(function()
	if gethui then
		ParentGui = gethui()
	elseif game:GetService('CoreGui') then
		ParentGui = game:GetService('CoreGui')
	end
end)
if not ParentGui then
	ParentGui = game.Players.LocalPlayer:WaitForChild('PlayerGui')
end

Library_Function.Gui.Parent = ParentGui
Library_Function.NotiGui.Parent = ParentGui
Library_Function.HideGui.Parent = ParentGui

Library.LogoImage = cache.UIColor["Logo Image"]
local onff = Instance.new("TextButton", Library_Function.HideGui)
onff.Name = "ToggleUI"
onff.BorderSizePixel = 0
onff.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
onff.BackgroundTransparency = 0.25
onff.AutoButtonColor = false
onff.Text = ""
onff.AnchorPoint = Vector2.new(0, 1)
onff.Size = UDim2.fromOffset(50, 50)
onff.Position = UDim2.new(0, 15, 1, -15)
onff.Active = true
makeDraggable(onff,onff)

local floatingLogo = Instance.new("ImageLabel", onff)
floatingLogo.Name = "Logo"
floatingLogo.Image = Library.LogoImage
floatingLogo.BackgroundTransparency = 1
floatingLogo.AnchorPoint = Vector2.new(0.5, 0.5)
floatingLogo.Position = UDim2.fromScale(0.5, 0.5)
floatingLogo.Size = UDim2.fromOffset(30, 30)

Library.ToggleKey = Enum.KeyCode.LeftControl

function Library.ToggleUI(...)
	Library_Function.Gui.Enabled = not Library_Function.Gui.Enabled
	cache.UIToggled = Library_Function.Gui.Enabled
	local size = cache.UIToggled and 40 or 30
	local timing = TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"])
	TweenService:Create(floatingLogo, timing, {Size = UDim2.fromOffset(size, size)}):Play()
	TweenService:Create(onff, timing, {BackgroundTransparency = cache.UIToggled and 0 or 0.25}):Play()
	return Library_Function.Gui.Enabled
end

onff.Activated:Connect(Library.ToggleUI)

uis.InputBegan:Connect(function(input, gameProcessed)
	if uis:GetFocusedTextBox() then return end
	local isCtrl = (input.KeyCode == Enum.KeyCode.LeftControl or input.KeyCode == Enum.KeyCode.RightControl)
	local isCustomKey = (Library.ToggleKey and input.KeyCode == Library.ToggleKey)
	if isCtrl or (isCustomKey and not gameProcessed) then
		Library.ToggleUI()
	end
end)
local onfff = Instance.new("UICorner", onff)
onfff.CornerRadius = UDim.new(1, 0)

function Library_Function.Getcolor(color)
	return {math.floor(color.r*255),math.floor(color.g*255),math.floor(color.b*255)}
end

local libCreateNoti = function(Setting)
	Setting = Setting or {}
	cache.TitleNameNoti = Setting.Title or Setting.Name or ""; 
	local Desc = Setting.Desc or Setting.Description or Setting.Content or Setting.Text or ""; 
	local Timeshow = Setting.ShowTime or Setting.Duration or Setting.Time or Setting.Delay or 10;

	local NotiFrame = Instance.new("Frame")
	local Noticontainer = Instance.new("Frame")
	local UICorner = Instance.new("UICorner")
	local Topnoti = Instance.new("Frame")
	local Ruafimg = Instance.new("ImageLabel")
	local RuafimgCorner = Instance.new("UICorner")
	local TextLabelNoti = Instance.new("TextLabel")
	local CloseContainer = Instance.new("Frame")
	local CloseImage = Instance.new("ImageLabel")
	local TextButton = Instance.new("TextButton")
	local TextLabelNoti2 = Instance.new("TextLabel")

	NotiFrame.Name = "NotiFrame"
	NotiFrame.Parent = NotiContainer
	NotiFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	NotiFrame.BackgroundTransparency = 1.000
	NotiFrame.ClipsDescendants = true
	NotiFrame.Position = UDim2.new(0, 0, 0, 0)
	NotiFrame.Size = UDim2.new(1, 0, 0, 0)
	NotiFrame.AutomaticSize = Enum.AutomaticSize.Y
	NotiFrame.ZIndex = 999999

	Noticontainer.Name = "Noticontainer"
	Noticontainer.Parent = NotiFrame
	Noticontainer.Position = UDim2.new(1, 0, 0, 0)
	Noticontainer.Size = UDim2.new(1, 0, 1, 6)
	Noticontainer.AutomaticSize = Enum.AutomaticSize.Y
	Noticontainer.BackgroundColor3 = cache.UIColor["Background 3 Color"]
	Noticontainer.ZIndex = 999999
	UICorner.CornerRadius = UDim.new(0, 4)
	UICorner.Parent = Noticontainer

	local notiStroke = Instance.new("UIStroke", Noticontainer)
	notiStroke.Thickness = 1
	notiStroke.Color = Color3.fromRGB(90, 90, 70)

	Topnoti.Name = "Topnoti"
	Topnoti.Parent = Noticontainer
	Topnoti.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	Topnoti.BackgroundTransparency = 1.000
	Topnoti.Position = UDim2.new(0, 0, 0, 5)
	Topnoti.Size = UDim2.new(1, 0, 0, 25)
	Topnoti.ZIndex = 999999

	Ruafimg.Name = "Ruafimg"
	Ruafimg.Parent = Topnoti
	Ruafimg.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	Ruafimg.BackgroundTransparency = 1.000
	Ruafimg.Position = UDim2.new(0, 5, 0, cache.T1 and 5 or 0)
	Ruafimg.Size = UDim2.new(0, cache.T1 and 30 or 25, 0, cache.T1 and 15 or 25)
	Ruafimg.Image = Library.LogoImage
	Ruafimg.ZIndex = 999999

	RuafimgCorner.CornerRadius = UDim.new(1, 0)
	RuafimgCorner.Name = "RuafimgCorner"
	RuafimgCorner.Parent = Ruafimg

	local colorR = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[1])
	local colorG = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[2])
	local colorB = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[3])
	local color = colorR .. ',' .. colorG .. ',' .. colorB
	TextLabelNoti.Text = "<font color=\"rgb(" .. color .. ")\">Teddy Hub</font> "..cache.TitleNameNoti

	TextLabelNoti.Name = "TextLabelNoti"
	TextLabelNoti.Parent = Topnoti
	TextLabelNoti.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextLabelNoti.BackgroundTransparency = 1.000
	TextLabelNoti.Position = UDim2.new(0, cache.T1 and 40 or 35, 0, 0)
	TextLabelNoti.Size = UDim2.new(1, cache.T1 and -40 or -35, 1, 0)
	TextLabelNoti.Font = Enum.Font.GothamBold
	TextLabelNoti.TextSize = 14.000
	TextLabelNoti.TextWrapped = true
	TextLabelNoti.TextXAlignment = Enum.TextXAlignment.Left
	TextLabelNoti.RichText = true
	TextLabelNoti.TextColor3 = cache.UIColor["GUI Text Color"]
	TextLabelNoti.ZIndex = 999999

	CloseContainer.Name = "CloseContainer"
	CloseContainer.Parent = Topnoti
	CloseContainer.AnchorPoint = Vector2.new(1, 0.5)
	CloseContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	CloseContainer.BackgroundTransparency = 1.000
	CloseContainer.Position = UDim2.new(1, -4, 0.5, 0)
	CloseContainer.Size = UDim2.new(0, 22, 0, 22)
	CloseContainer.ZIndex = 999999

	CloseImage.Name = "CloseImage"
	CloseImage.Parent = CloseContainer
	CloseImage.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	CloseImage.BackgroundTransparency = 1.000
	CloseImage.Size = UDim2.new(1, 0, 1, 0)
	CloseImage.Image = "rbxassetid://3926305904"
	CloseImage.ImageRectOffset = Vector2.new(284, 4)
	CloseImage.ImageRectSize = Vector2.new(24, 24)
	local closeIconColor = Color3.fromRGB(240, 240, 230)
	local closeIconHoverColor = Color3.fromRGB(255, 206, 27)
	CloseImage.ImageColor3 = closeIconColor
	CloseImage.ZIndex = 999999

	TextButton.Parent = CloseContainer
	TextButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextButton.BackgroundTransparency = 1.000
	TextButton.Size = UDim2.new(1, 0, 1, 0)
	TextButton.Font = Enum.Font.SourceSans
	TextButton.Text = ""
	TextButton.TextColor3 = Color3.fromRGB(0, 0, 0)
	TextButton.TextSize = 14.000
	TextButton.ZIndex = 1000000
	if Desc and Desc ~= "" then
		TextLabelNoti2.Name = 'TextColor'
		TextLabelNoti2.Parent = Noticontainer
		TextLabelNoti2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TextLabelNoti2.BackgroundTransparency = 1.000
		TextLabelNoti2.Position = UDim2.new(0, 10, 0, 35)
		TextLabelNoti2.Size = UDim2.new(1, -15, 0, 0)
		TextLabelNoti2.Font = Enum.Font.GothamBold
		TextLabelNoti2.Text = Desc
		TextLabelNoti2.TextSize = 14.000
		TextLabelNoti2.TextXAlignment = Enum.TextXAlignment.Left
		TextLabelNoti2.RichText = true
		TextLabelNoti2.TextColor3 = cache.UIColor["Text Color"]
		TextLabelNoti2.AutomaticSize = Enum.AutomaticSize.Y
		TextLabelNoti2.TextWrapped = true
		TextLabelNoti2.ZIndex = 999999
	end

	local function remove()
		TweenService:Create(Noticontainer,TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{Position = UDim2.new(1,0,0,0)}):Play()
		wait(.25)
		NotiFrame:Destroy()
	end

	TweenService:Create(Noticontainer,TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{Position = UDim2.new(0,0,0,0)}):Play()

	TextButton.MouseEnter:Connect(function()
		TweenService:Create(CloseImage, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{ImageColor3 = closeIconHoverColor}):Play()
	end)

	TextButton.MouseLeave:Connect(function()
		TweenService:Create(CloseImage, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{ImageColor3 = closeIconColor}):Play()
	end)

	TextButton.MouseButton1Click:Connect(function()
		wait(.25)
		remove()
	end)

	spawn(function()
		wait(Timeshow)
		remove()
	end)

end

function Library.Notify(...)
	local args = {...}
	local Setting, bypass
	if args[1] == Library or (type(args[1]) == "table" and (args[1].Notify or args[1].CreateMain or args[1].CreateSection or args[1].Options)) then
		Setting = args[2] or {}
		bypass = args[3]
	else
		Setting = args[1] or {}
		bypass = args[2]
	end
	Setting = Setting or {}
	if not cache.Config or bypass then
		local s, e = pcall(function()
			libCreateNoti(Setting)
		end)
		if e then
			warn("[Notify Error]:", e)
		end
	end
end

Library.CreateNoti = Library.Notify

function Library.CreateMain(Setting)

	Setting = Setting or {}
	local TitleNameMain = "by vhai"
	cache.MainDesc = Setting.Desc or ""

	local djtmemay = false
	cac = false

	local Main = Instance.new("Frame")
	local maingui = Instance.new("ImageLabel")
	local MainCorner = Instance.new("UICorner")
	local TopMain = Instance.new("Frame")
	local Ruafimg = Instance.new("ImageLabel")
	local TextLabelMain = Instance.new("TextLabel")
	local PageControl = Instance.new("Frame")
	local UICorner = Instance.new("UICorner")
	local ControlList = Instance.new("ScrollingFrame")
	local UIListLayout = Instance.new("UIListLayout")
	local ControlTitle = Instance.new("TextLabel")
	local MainPage = Instance.new("Frame")
	local UIPage = Instance.new("UIPageLayout")
	local Concacontainer = Instance.new("Frame")
	local Concacmain = Instance.new("Frame")
	local MainContainer

	Main.Name = "Main"
	Main.Parent = Library_Function.Gui
	Main.BackgroundColor3 = Color3.fromRGB(42, 42, 42)
	Main.BackgroundTransparency = 1.000
	Main.Position = UDim2.new(0.5, 0, 0.5, 0)
	Main.AnchorPoint = Vector2.new(0.5, 0.5)
	Main.Size = UDim2.new(0, 629, 0, 359)

	makeDraggable(Main, Main)

	maingui.Name = "maingui"
	maingui.Parent = Main
	maingui.AnchorPoint = Vector2.new(0.5, 0.5)
	maingui.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	maingui.BackgroundTransparency = 1.000
	maingui.Position = UDim2.new(0.5, 0, 0.5, 0)
	maingui.Selectable = true
	maingui.Size = UDim2.new(1, 30, 1, 30)
	maingui.Image = "rbxassetid://129781592728096"
	maingui.ScaleType = Enum.ScaleType.Slice
	maingui.SliceCenter = Rect.new(15, 15, 175, 175)
	maingui.SliceScale = 1.300
	maingui.ImageColor3 = cache.UIColor["Border Color"]
	maingui.ImageTransparency = 1

	maingui.ImageColor3 = cache.UIColor['Title Text Color']
	local colorR = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[1])
	local colorG = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[2])
	local colorB = tostring(Library_Function.Getcolor(cache.UIColor['Title Text Color'])[3])
	local color = colorR .. ',' .. colorG .. ',' .. colorB
	local displayTitle = tostring(Setting.Title or "Teddy Hub"):gsub("&", "&amp;"):gsub("<", "&lt;"):gsub(">", "&gt;")
	local displayDesc = Setting.Desc or Setting.Subtitle or "- Blox Fruits"

	MainContainer = Instance.new("ImageLabel")
	MainContainer.Name = "MainContainer"
	MainContainer.Parent = Main
	MainContainer.BackgroundColor3 = cache.UIColor['Background Main Color']
	MainContainer.Size = UDim2.new(1, 0, 1, 0)

	local uistr = Instance.new("UIStroke", MainContainer)
	uistr.Thickness = 1
	uistr.Color = Color3.fromRGB(90, 90, 70)

	local uigradient = Instance.new("UIGradient", MainContainer)
	uigradient.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 255, 255)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(200, 200, 200))
	}
	uigradient.Rotation = 90
	uigradient.Transparency = NumberSequence.new{
		NumberSequenceKeypoint.new(0, 0.92),
		NumberSequenceKeypoint.new(1, 0.92)
	}

	cache.ReadyForGuiLoaded = true
	MainCorner.CornerRadius = UDim.new(0, 4)
	MainCorner.Name = "MainCorner"
	MainCorner.Parent = MainContainer

	Concacontainer.Name = "Concacontainer"
	Concacontainer.Parent = MainContainer
	Concacontainer.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Concacontainer.BackgroundTransparency = 1.000
	Concacontainer.ClipsDescendants = true
	Concacontainer.Position = UDim2.new(0, 0, 0, 30)
	Concacontainer.Size = UDim2.new(1, 0, 1, -30)

	Concacmain.Name = "Concacmain"
	Concacmain.Parent = Concacontainer
	Concacmain.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Concacmain.BackgroundTransparency = 1.000
	Concacmain.Selectable = true
	Concacmain.Size = UDim2.new(1, 0, 1, 0)

	TopMain.Name = "TopMain"
	TopMain.Parent = MainContainer
	TopMain.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	TopMain.BackgroundTransparency = 1.000
	TopMain.Size = UDim2.new(1, 0, 0, 25)

	local TopStroke = Instance.new("Frame", TopMain)
	TopStroke.Name = "TopStroke"
	TopStroke.BackgroundColor3 = Color3.fromRGB(90, 90, 70)
	TopStroke.BackgroundTransparency = 0.6
	TopStroke.BorderSizePixel = 0
	TopStroke.Position = UDim2.new(0, 0, 1, -1)
	TopStroke.Size = UDim2.new(1, 0, 0, 1)

	Ruafimg.Name = "Ruafimg"
	Ruafimg.Parent = TopMain
	Ruafimg.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	Ruafimg.BackgroundTransparency = 1.000
	Ruafimg.Position = UDim2.new(0, 5, 0, cache.T1 and 5 or 0)
	Ruafimg.Size = UDim2.new(0, cache.T1 and 30 or 25, 0, cache.T1 and 15 or 25)
	Ruafimg.Image = Library.LogoImage


	TextLabelMain.Name = "TextLabelMain"
	TextLabelMain.Parent = TopMain
	TextLabelMain.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	TextLabelMain.BackgroundTransparency = 1.000
	TextLabelMain.Position = UDim2.new(0, 220, 0, 0)
	TextLabelMain.Size = UDim2.new(1, -35, 1, 0)
	TextLabelMain.Font = Enum.Font.GothamBold
	TextLabelMain.RichText = true
	TextLabelMain.TextSize = 16.000
	TextLabelMain.TextWrapped = true
	TextLabelMain.TextXAlignment = Enum.TextXAlignment.Left
	TextLabelMain.TextColor3 = Color3.fromRGB(235, 235, 230)

	TextLabelMain.Text = '<font color="rgb(' .. color .. ')">' .. displayTitle .. "</font> " .. displayDesc

	PageControl.Name = "Background1"
	PageControl.Parent = Concacmain
	PageControl.Position = UDim2.new(0, 5, 0, 0)
	PageControl.Size = UDim2.new(0, 180, 0, 325)
	PageControl.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]
	PageControl.BackgroundColor3 = cache.UIColor["Background 1 Color"]

	local pageControlStroke = Instance.new("UIStroke", PageControl)
	pageControlStroke.Color = Color3.fromRGB(90, 90, 70)
	pageControlStroke.Thickness = 1
	local pageControlGradient = Instance.new("UIGradient", PageControl)
	pageControlGradient.Color = ColorSequence.new{
		ColorSequenceKeypoint.new(0, cache.UIColor["Background 1 Color"]),
		ColorSequenceKeypoint.new(1, cache.UIColor["Background 2 Color"])
	}
	pageControlGradient.Rotation = 90
	pageControlGradient.Transparency = NumberSequence.new{
		NumberSequenceKeypoint.new(0, 0.06),
		NumberSequenceKeypoint.new(1, 0.12)
	}

	UICorner.CornerRadius = UDim.new(0, 4)
	UICorner.Parent = PageControl

	ControlList.Name = "ControlList"
	ControlList.Parent = PageControl
	ControlList.Active = true
	ControlList.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	ControlList.BackgroundTransparency = 1.000
	ControlList.BorderColor3 = Color3.fromRGB(27, 42, 53)
	ControlList.BorderSizePixel = 0
	ControlList.Position = UDim2.new(0, 0, 0, 30)
	ControlList.Size = UDim2.new(1, -5, 1, -30)
	ControlList.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
	ControlList.CanvasSize = UDim2.new(0, 0, 0, 0)
	ControlList.ScrollBarThickness = 5
	ControlList.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"

	UIListLayout.Parent = ControlList
	UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
	UIListLayout.Padding = UDim.new(0, 5)

	ControlTitle.Name = "GUITextColor"
	ControlTitle.Parent = PageControl
	ControlTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	ControlTitle.BackgroundTransparency = 1.000
	ControlTitle.Position = UDim2.new(0, 5, 0, 0)
	ControlTitle.Size = UDim2.new(1, 0, 0, 25)
	ControlTitle.Font = Enum.Font.GothamBold
	ControlTitle.Text = TitleNameMain
	ControlTitle.TextSize = 14.000
	ControlTitle.TextXAlignment = Enum.TextXAlignment.Center
	ControlTitle.TextColor3 = cache.UIColor["GUI Text Color"]

	MainPage.Name = "MainPage"
	MainPage.Parent = Concacmain
	MainPage.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
	MainPage.BackgroundTransparency = 1.000
	MainPage.ClipsDescendants = true
	MainPage.Position = UDim2.new(0, 190, 0, 0)
	MainPage.Size = UDim2.new(0, 435, 0, 325)

	UIPage.Name = "UIPage"
	UIPage.Parent = MainPage
	UIPage.FillDirection = Enum.FillDirection.Vertical
	UIPage.SortOrder = Enum.SortOrder.LayoutOrder
	UIPage.EasingDirection = Enum.EasingDirection.InOut
	UIPage.EasingStyle = Enum.EasingStyle.Quart
	UIPage.Padding = UDim.new(0, 10)
	UIPage.TweenTime = cache.UIColor["Tween Animation 1 Speed"]
    UIPage.ScrollWheelInputEnabled = false
    UIPage.TouchInputEnabled = false
    UIPage.GamepadInputEnabled = false

    local selectedPage
    local function selectPage(page, restore)
        if not page or page.Parent ~= MainPage then return end
        selectedPage = page
        local originalTweenTime = UIPage.TweenTime
        if restore then
            UIPage.TweenTime = 0
            -- Force layout to recalculate even when CurrentPage already equals the selected tab.
            for _, other in ipairs(MainPage:GetChildren()) do
                if other:IsA("GuiObject") and other ~= page then
                    local visible = other.Visible
                    other.Visible = true
                    UIPage:JumpTo(other)
                    other.Visible = visible
                    break
                end
            end
        end
        page.Visible = true
        UIPage:JumpTo(page)
        UIPage.TweenTime = originalTweenTime
    end
    game:GetService("Players").LocalPlayer.CharacterAdded:Connect(function()
        task.defer(function()
            if not MainPage.Parent then return end
            RunService.RenderStepped:Once(function()
                if MainPage.Parent then selectPage(selectedPage or UIPage.CurrentPage, true) end
            end)
        end)
    end)


	UIListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
		ControlList.CanvasSize = UDim2.new(0, 0, 0, UIListLayout.AbsoluteContentSize.Y + 5)
	end)

	local Shadow = Instance.new("ImageLabel", Main)
	Shadow.Name = "Shadow"
	Shadow.AnchorPoint = Vector2.new(0.5, 0.5)
	Shadow.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
	Shadow.BackgroundTransparency = 1
	Shadow.Position = UDim2.new(0.5, 0, 0.5, 0)
	Shadow.Size = UDim2.new(1, 40, 1, 40)
	Shadow.ZIndex = 0
	Shadow.Image = "rbxassetid://5028857084"
	Shadow.ImageTransparency = 0.35
	Shadow.ScaleType = Enum.ScaleType.Slice
	Shadow.SliceCenter = Rect.new(24, 24, 276, 276)

	
	local PageSearch = Instance.new("Frame")
	local PageSearchCorner = Instance.new("UICorner")
	local SearchFrame = Instance.new("Frame")
	local SearchIcon = Instance.new("ImageLabel")
	local SearchBox = Instance.new("TextBox")

	PageSearch.Name = "PageSearch"
	PageSearch.Parent = PageControl
	PageSearch.AnchorPoint = Vector2.new(1, 0)
	PageSearch.BackgroundColor3 = cache.UIColor["Background 2 Color"]
	PageSearch.Position = UDim2.new(1, -5, 0, 5)
	PageSearch.Size = UDim2.fromOffset(170, 25)
	PageSearch.ClipsDescendants = true

	PageSearchCorner.CornerRadius = UDim.new(0, 4)
	PageSearchCorner.Name = "PageSearchCorner"
	PageSearchCorner.Parent = PageSearch

	SearchFrame.Name = "SearchFrame"
	SearchFrame.Parent = PageSearch
	SearchFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	SearchFrame.BackgroundTransparency = 1.000
	SearchFrame.Size = UDim2.new(0, 25, 1, 0)

	SearchIcon.Name = "SearchIcon"
	SearchIcon.Parent = SearchFrame
	SearchIcon.AnchorPoint = Vector2.new(0.5, 0.5)
	SearchIcon.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	SearchIcon.BackgroundTransparency = 1.000
	SearchIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
	SearchIcon.Size = UDim2.new(0, 16, 0, 16)
	SearchIcon.Image = "rbxassetid://8154282545"
	SearchIcon.ImageColor3 = Color3.fromRGB(240, 240, 230)

	SearchBox.Name = "SearchBox"
	SearchBox.Parent = PageSearch
	SearchBox.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	SearchBox.BackgroundTransparency = 1.000
	SearchBox.Position = UDim2.new(0, 30, 0, 0)
	SearchBox.Size = UDim2.new(1, -30, 1, 0)
	SearchBox.Font = Enum.Font.GothamBold
	SearchBox.Text = ""
	SearchBox.TextSize = 14.000
	SearchBox.TextXAlignment = Enum.TextXAlignment.Left
	SearchBox.PlaceholderText = "Search section or Function..."
	SearchBox.PlaceholderColor3 = Color3.fromRGB(170, 170, 160)
	SearchBox.TextColor3 = Color3.fromRGB(235, 235, 230)
	local Main_Function = {}

	local LayoutOrderBut = -1
	local LayoutOrder = -1
	local PageCounter = 1

	function Main_Function.CreatePage(Setting)

		local Page_Name = tostring(Setting.Page_Name) 
		local Page_Title = tostring(Setting.Page_Title)

		LayoutOrder = LayoutOrder + 1
		LayoutOrderBut = LayoutOrderBut + 1

		--Control 
		local PageName = Instance.new("Frame")
		local Frame = Instance.new("Frame")
		local TabNameCorner = Instance.new("UICorner")
		local Line = Instance.new("Frame")
		local InLine = Instance.new("Frame")
		local LineCorner = Instance.new("UICorner")
		local TabTitleContainer = Instance.new("Frame")
		local TabTitle = Instance.new("TextLabel")
		local PageButton = Instance.new("TextButton")


		PageName.Name = Page_Name.."_Control"
		PageName.Parent = ControlList
		PageName.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageName.BackgroundTransparency = 1.000
		PageName.Size = UDim2.new(1, -10, 0, 25)
		PageName.LayoutOrder = LayoutOrderBut

		Frame.Parent = PageName
		Frame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		Frame.BackgroundTransparency = 1.000
		Frame.Position = UDim2.new(0, 5, 0, 0)
		Frame.Size = UDim2.new(1, -5, 1, 0)

		TabNameCorner.CornerRadius = UDim.new(0, 4)
		TabNameCorner.Name = "TabNameCorner"
		TabNameCorner.Parent = Frame

		Line.Name = "Line"
		Line.Parent = Frame
		Line.AnchorPoint = Vector2.new(0, 0.5)
		Line.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		Line.BackgroundTransparency = 1.000
		Line.Position = UDim2.new(0, 0, 0.5, 0)
		Line.Size = UDim2.new(0, 14, 1, 0)

		InLine.Name = "PageInLine"
		InLine.Parent = Line
		InLine.AnchorPoint = Vector2.new(0.5, 0.5)
		InLine.BorderSizePixel = 0
		InLine.Position = UDim2.new(0.5, 0, 0.5, 0)
		InLine.Size = UDim2.new(1, -10, 1, -10)
		InLine.BackgroundColor3 = cache.UIColor["Page Selected Color"]
		InLine.BackgroundTransparency = 1.000

		LineCorner.Name = "LineCorner"
		LineCorner.Parent = InLine

		TabTitleContainer.Name = "TabTitleContainer"
		TabTitleContainer.Parent = Frame
		TabTitleContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TabTitleContainer.BackgroundTransparency = 1.000
		TabTitleContainer.Position = UDim2.new(0, 15, 0, 0)
		TabTitleContainer.Size = UDim2.new(1, -15, 1, 0)

		TabTitle.Name = "GUITextColor"
		TabTitle.Parent = TabTitleContainer
		TabTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		TabTitle.BackgroundTransparency = 1.000
		TabTitle.Size = UDim2.new(1, 0, 1, 0)
		TabTitle.Font = Enum.Font.GothamBold
		TabTitle.Text = Page_Name
		TabTitle.TextColor3 = Color3.fromRGB(230, 230, 230)
		TabTitle.TextSize = 14.000
		TabTitle.TextXAlignment = Enum.TextXAlignment.Left
		TabTitle.TextColor3 = cache.UIColor["GUI Text Color"]

		PageButton.Name = "PageButton"
		PageButton.Parent = PageName
		PageButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageButton.BackgroundTransparency = 1.000
		PageButton.Size = UDim2.new(1, 0, 1, 0)
		PageButton.Font = Enum.Font.SourceSans
		PageButton.Text = ""
		PageButton.TextColor3 = Color3.fromRGB(0, 0, 0)
		PageButton.TextSize = 14.000

		-- Container

		local PageContainer = Instance.new("Frame")
		local UICorner = Instance.new("UICorner")
		local PageTitle = Instance.new("TextLabel")
		local PageList = Instance.new("ScrollingFrame")
		local Pagelistlayout = Instance.new("UIListLayout")
		
		local CurrentPage = PageCounter
		PageCounter = PageCounter + 1
		PageContainer.Name = "Page" .. CurrentPage
		PageContainer.Parent = MainPage
		PageContainer.BackgroundColor3 = cache.UIColor["Background 1 Color"]
		PageContainer.Position = UDim2.new(0, 190, 0, 30)
		PageContainer.Size = UDim2.new(0, 435, 0, 325)
		PageContainer.LayoutOrder = LayoutOrder
		PageContainer.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

		UICorner.CornerRadius = UDim.new(0, 4)
		UICorner.Parent = PageContainer

		PageTitle.Name = "GUITextColor"
		PageTitle.Parent = PageContainer
		PageTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageTitle.BackgroundTransparency = 1.000
		PageTitle.Position = UDim2.new(0, 5, 0, 0)
		PageTitle.Size = UDim2.new(1, 0, 0, 25)
		PageTitle.Font = Enum.Font.GothamBold
		PageTitle.Text = Page_Title
		PageTitle.TextSize = 16.000
		PageTitle.TextXAlignment = Enum.TextXAlignment.Left
		PageTitle.TextColor3 = cache.UIColor["GUI Text Color"]

		PageList.Name = "PageList"
		PageList.Parent = PageContainer
		PageList.Active = true
		PageList.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
		PageList.BackgroundTransparency = 1.000
		PageList.BorderColor3 = Color3.fromRGB(27, 42, 53)
		PageList.BorderSizePixel = 0
		PageList.Position = UDim2.new(0, 5, 0, 30)
		PageList.Size = UDim2.new(1, -10, 1, -30)
		PageList.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
		PageList.ScrollBarThickness = 5
		PageList.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
		PageList.ScrollingEnabled = true
		PageList.VerticalScrollBarInset = Enum.ScrollBarInset.Always

		Pagelistlayout.Name = "Pagelistlayout"
		Pagelistlayout.Parent = PageList
		Pagelistlayout.SortOrder = Enum.SortOrder.LayoutOrder
		Pagelistlayout.Padding = UDim.new(0, 5)
		Pagelistlayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
			PageList.CanvasSize = UDim2.new(0, 0, 0, Pagelistlayout.AbsoluteContentSize.Y)
		end)


		local PageSearch = Instance.new("Frame")
		local PageSearchCorner = Instance.new("UICorner")
		local SearchFrame = Instance.new("Frame")
		local SearchIcon = Instance.new("ImageLabel")
		local SearchButton = Instance.new("TextButton")
		local SearchBox = Instance.new("TextBox")

		PageSearch.Name = "Page Search"
		PageSearch.Parent = PageContainer
		PageSearch.AnchorPoint = Vector2.new(1, 0)
		PageSearch.BackgroundColor3 = cache.UIColor["Background 2 Color"]
		PageSearch.Position = UDim2.new(1, -5, 0, 5)
		PageSearch.Size = UDim2.new(0, 20, 0, 20)
		PageSearch.ClipsDescendants = true

		PageSearchCorner.CornerRadius = UDim.new(0, 2)
		PageSearchCorner.Name = "PageSearchCorner"
		PageSearchCorner.Parent = PageSearch

		SearchFrame.Name = "SearchFrame"
		SearchFrame.Parent = PageSearch
		SearchFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchFrame.BackgroundTransparency = 1.000
		SearchFrame.Size = UDim2.new(0, 20, 0, 20)

		SearchIcon.Name = "SearchIcon"
		SearchIcon.Parent = SearchFrame
		SearchIcon.AnchorPoint = Vector2.new(0.5, 0.5)
		SearchIcon.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchIcon.BackgroundTransparency = 1.000
		SearchIcon.Position = UDim2.new(0.5, 0, 0.5, 0)
		SearchIcon.Size = UDim2.new(0, 16, 0, 16)
		SearchIcon.Image = "rbxassetid://8154282545"
		SearchIcon.ImageColor3 = cache.UIColor["Search Icon Color"]

		SearchButton.Name = "Search Button"
		SearchButton.Parent = SearchFrame
		SearchButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchButton.BackgroundTransparency = 1.000
		SearchButton.Size = UDim2.new(1, 0, 1, 0)
		SearchButton.Font = Enum.Font.SourceSans
		SearchButton.Text = ""
		SearchButton.TextColor3 = Color3.fromRGB(0, 0, 0)
		SearchButton.TextSize = 14.000

		SearchBox.Name = "Search Box"
		SearchBox.Parent = PageSearch
		SearchBox.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		SearchBox.BackgroundTransparency = 1.000
		SearchBox.Position = UDim2.new(0, 30, 0, 0)
		SearchBox.Size = UDim2.new(1, -30, 1, 0)
		SearchBox.Font = Enum.Font.GothamBold
		SearchBox.Text = ""
		SearchBox.TextSize = 14.000
		SearchBox.TextXAlignment = Enum.TextXAlignment.Left
		SearchBox.PlaceholderText = "Search Section name"
		SearchBox.PlaceholderColor3 = Color3.fromRGB(170, 170, 160)
		SearchBox.TextColor3 = Color3.fromRGB(235, 235, 230)

		local Openned = false

		SearchButton.MouseEnter:Connect(function()
			TweenService:Create(SearchIcon,TweenInfo.new(cache.UIColor["Tween Animation 3 Speed"]),{ImageColor3 = cache.UIColor["Search Icon Highlight Color"]}):Play()
		end)

		SearchButton.MouseLeave:Connect(function()
			TweenService:Create(SearchIcon,TweenInfo.new(cache.UIColor["Tween Animation 3 Speed"]),{ImageColor3 = cache.UIColor["Search Icon Color"]}):Play()
		end)

		SearchButton.MouseButton1Click:Connect(function()
			Openned = not Openned
			local size = Openned and UDim2.new(0,150,0,20) or  UDim2.new(0,20,0,20)
			game.TweenService:Create(PageSearch,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Size = size}):Play()
		end)
		SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
			local query = SearchBox.Text:lower()
			for section, tab in pairs(cache.listtab) do
				if tab[2] == PageContainer then
					tab.SectionQuery = query
					section.Visible = tab.MainMatch ~= false and tab.Name:lower():find(query, 1, true) ~= nil
				end
			end
		end)
		for i,v in pairs(ControlList:GetChildren()) do
			if not (v:IsA('UIListLayout')) then
				if i == 2 then 
					v.Frame.Line.PageInLine.BackgroundTransparency = 0
				end
			end
		end

		PageButton.MouseButton1Click:Connect(function()
            if UIPage.CurrentPage == PageContainer then
                selectPage(PageContainer, true)
                return
            end

			for i,v in pairs(MainPage:GetChildren()) do
				if not (v:IsA('UIPageLayout')) and not (v:IsA('UICorner')) then
					v.Visible = false
				end
			end

			PageContainer.Visible = true 
			selectPage(PageContainer, false)

			for i,v in next, ControlList:GetChildren() do
				if not (v:IsA('UIListLayout')) then
					if v.Name == Page_Name.."_Control" then 
						TweenService:Create(v.Frame.Line.PageInLine,TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
							BackgroundTransparency = 0
						}):Play()
					else
						TweenService:Create(v.Frame.Line.PageInLine,TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
							BackgroundTransparency = 1
						}):Play()
					end
				end
			end
		end)
		--cache.listtab[PageName] = {}
		local pageFunction = {}
		function pageFunction.CreateSection(...)
			local args = {...}
			local Section_Name = args[1]
			local Toggleable = args[2]
			local SectionGap = args[3]
			local SectionColor = args[4]
			if args[1] == pageFunction or (type(args[1]) == "table" and (args[1].CreateSection or args[1].AddSection)) then
				Section_Name = args[2]
				Toggleable = args[3]
				SectionGap = args[4]
				SectionColor = args[5]
			end
			if type(Section_Name) == "table" then
				Section_Name = Section_Name.Section_Name or Section_Name.Name or Section_Name.Title or tostring(Section_Name)
			end
			Section_Name = tostring(Section_Name or "Section")
			local secNameLower = Section_Name:lower()
			local isStatusSection = secNameLower:find("status") ~= nil
			Toggleable = Toggleable or false

			local Section = Instance.new("Frame")
			local UICorner = Instance.new("UICorner")
			local Topsec = Instance.new("Frame")
			local Sectiontitle = Instance.new("TextLabel")
			local Linesec = Instance.new("Frame")
			local UIGradient = Instance.new("UIGradient")
			local SectionList = Instance.new("UIListLayout")
			cache.listtab[Section] = {
				[1] = PageName,
				[2] = PageContainer,
				[3] = Section,
				Name = Section_Name,
			}
			cache.listfunction[Section] = {}
			Section.Name = Section_Name.."_Dot"
			Section.Parent = PageList
			Section.Size = UDim2.new(1, -5, 0, 30)
			Section.BackgroundColor3 = cache.UIColor["Background 3 Color"]
			Section.BackgroundTransparency = 0.25
			Section.ClipsDescendants = true

			local sectionStroke = Instance.new("UIStroke", Section)
			sectionStroke.Color = Color3.fromRGB(90, 90, 70)
			sectionStroke.Thickness = 1

			UICorner.CornerRadius = UDim.new(0, 4)
			UICorner.Parent = Section
			local sectionGradient = Instance.new("UIGradient", Section)
			sectionGradient.Color = ColorSequence.new{
				ColorSequenceKeypoint.new(0, Color3.fromRGB(38, 38, 46)),
				ColorSequenceKeypoint.new(1, Color3.fromRGB(48, 48, 56))
			}
			sectionGradient.Rotation = 90
			sectionGradient.Transparency = NumberSequence.new{
				NumberSequenceKeypoint.new(0, 0.05),
				NumberSequenceKeypoint.new(1, 0.15)
			}

			Topsec.Name = "Topsec"
			Topsec.Parent = Section
			Topsec.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
			Topsec.BackgroundTransparency = 1.000
			Topsec.Size = UDim2.new(0, 415, 0, 30)

			Sectiontitle.Name = "Sectiontitle"
			Sectiontitle.Parent = Topsec
			Sectiontitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
			Sectiontitle.BackgroundTransparency = 1.000
			Sectiontitle.Size = UDim2.new(1, 0, 1, 0)
			Sectiontitle.Font = Enum.Font.GothamBold
			Sectiontitle.Text = Section_Name
			Sectiontitle.TextSize = 14.000
			Sectiontitle.TextColor3 = SectionColor and SectionColor or  cache.UIColor["Section Text Color"]

			Linesec.Name = "Linesec"
			Linesec.Parent = Topsec
			Linesec.AnchorPoint = Vector2.new(0.5, 1)
			Linesec.BorderSizePixel = 0
			Linesec.Position = UDim2.new(0.5, 0, 1, -2)
			Linesec.Size = UDim2.new(1, -10, 0, 2)
			Linesec.BackgroundColor3 = SectionColor and SectionColor or cache.UIColor["Section Underline Color"]

			local LineShadow = Instance.new("ImageLabel", Linesec)
			LineShadow.Name = "LineShadow"
			LineShadow.AnchorPoint = Vector2.new(0.5, 0.5)
			LineShadow.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
			LineShadow.BackgroundTransparency = 1
			LineShadow.Position = UDim2.new(0.5, 0, 0.5, 0)
			LineShadow.Size = UDim2.new(1, 8, 1, 8)
			LineShadow.ZIndex = 0
			LineShadow.Image = "rbxassetid://5028857084"
			LineShadow.ImageTransparency = 0.6
			LineShadow.ScaleType = Enum.ScaleType.Slice
			LineShadow.SliceCenter = Rect.new(24, 24, 276, 276)

			UIGradient.Transparency = NumberSequence.new{
				NumberSequenceKeypoint.new(0, 1),
				NumberSequenceKeypoint.new(0.5, 0),
				NumberSequenceKeypoint.new(0.51, 0.02),
				NumberSequenceKeypoint.new(1, 1)
			}
			UIGradient.Parent = Linesec

			local SizeSectionY
			local sectionIsVisible = false

			if Toggleable then

				local VisibilitySectionFrame = Instance.new("Frame")
				local VisibilitySectionFrameCorner = Instance.new("UICorner")
				local visibility = Instance.new("ImageButton")
				local visibility_off = Instance.new("ImageButton")
				local VisibilityButton = Instance.new("TextButton")

				VisibilityButton.Name = "VisibilityButton"
				VisibilityButton.Parent = Topsec
				VisibilityButton.AnchorPoint = Vector2.new(1, 0.5)
				VisibilityButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
				VisibilityButton.BackgroundTransparency = 1.000
				VisibilityButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
				VisibilityButton.BorderSizePixel = 0
				VisibilityButton.Font = Enum.Font.SourceSans
				VisibilityButton.Text = ""
				VisibilityButton.TextColor3 = Color3.fromRGB(0, 0, 0)
				VisibilityButton.TextSize = 14.000
				VisibilityButton.ZIndex = 2
				VisibilityButton.Position = UDim2.new(1, -5, 0.5, 0)
				VisibilityButton.Size = UDim2.new(0, 20, 0, 20)

				VisibilitySectionFrame.Name = "VisibilitySectionFrame"
				VisibilitySectionFrame.Parent = Topsec
				VisibilitySectionFrame.AnchorPoint = Vector2.new(1, 0.5)
				VisibilitySectionFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
				VisibilitySectionFrame.BorderColor3 = Color3.fromRGB(0, 0, 0)
				VisibilitySectionFrame.BorderSizePixel = 0
				VisibilitySectionFrame.Position = UDim2.new(1, -5, 0.5, 0)
				VisibilitySectionFrame.Size = UDim2.new(0, 20, 0, 20)

				VisibilitySectionFrameCorner.CornerRadius = UDim.new(0, 4)
				VisibilitySectionFrameCorner.Name = "VisibilitySectionFrameCorner"
				VisibilitySectionFrameCorner.Parent = VisibilitySectionFrame

				visibility.Name = "visibility"
				visibility.Parent = VisibilitySectionFrame
				visibility.AnchorPoint = Vector2.new(0.5, 0.5)
				visibility.BackgroundTransparency = 1.000
				visibility.LayoutOrder = 4
				visibility.Position = UDim2.new(0.5, 0, 0.5, 0)
				visibility.Size = UDim2.new(1, -4, 1, -4)
				visibility.ZIndex = 2
				visibility.Image = "rbxassetid://3926307971"
				visibility.ImageRectOffset = Vector2.new(84, 44)
				visibility.ImageRectSize = Vector2.new(36, 36)
				visibility.ImageTransparency = 1

				visibility_off.Name = "visibility_off"
				visibility_off.Parent = VisibilitySectionFrame
				visibility_off.AnchorPoint = Vector2.new(0.5, 0.5)
				visibility_off.BackgroundTransparency = 1.000
				visibility_off.LayoutOrder = 4
				visibility_off.Position = UDim2.new(0.5, 0, 0.5, 0)
				visibility_off.Size = UDim2.new(1, -4, 1, -4)
				visibility_off.ZIndex = 2
				visibility_off.Image = "rbxassetid://3926307971"
				visibility_off.ImageRectOffset = Vector2.new(564, 44)
				visibility_off.ImageRectSize = Vector2.new(36, 36)
				visibility_off.ImageTransparency = 0

				VisibilityButton.MouseButton1Down:Connect(function()
					sectionIsVisible = not sectionIsVisible
					TweenService:Create(visibility, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]/2),{
						ImageTransparency = sectionIsVisible and 0 or 1
					}):Play()
					wait(cache.UIColor["Tween Animation 1 Speed"]/4)
					TweenService:Create(visibility_off, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]/2),{
						ImageTransparency = sectionIsVisible and 1 or 0
					}):Play()
					TweenService:Create(Section, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
						Size =  UDim2.new(1, -5, 0, (sectionIsVisible and SizeSectionY or 30)) 
					}):Play()
				end)
			end
			if SectionGap then
				local SectionGap = Instance.new("Frame")
				SectionGap.Name = "SectionGap"
				SectionGap.Parent = PageList
				SectionGap.Size = UDim2.new(1, -5, 0, 30)
				SectionGap.ClipsDescendants = true
				SectionGap.Transparency = 1
			end

			UIGradient.Transparency = NumberSequence.new{NumberSequenceKeypoint.new(0.00, 1.00), NumberSequenceKeypoint.new(0.50, 0.00), NumberSequenceKeypoint.new(0.51, 0.02), NumberSequenceKeypoint.new(1.00, 1.00)}
			UIGradient.Parent = Linesec

			SectionList.Name = "SectionList"
			SectionList.Parent = Section
			SectionList.SortOrder = Enum.SortOrder.LayoutOrder
			SectionList.Padding = UDim.new(0, 5)

			 local lastKnownHeight = -1

			SectionList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
                local newHeight = SectionList.AbsoluteContentSize.Y + 5
                
                -- Thêm "điều kiện bảo vệ": Chỉ chạy code nếu chiều cao thực sự thay đổi
                if newHeight == lastKnownHeight then
                    return
                end
                lastKnownHeight = newHeight -- Cập nhật chiều cao mới

				if (not Toggleable) then
					Section.Size = UDim2.new(1, -5, 0, newHeight)
				end
				SizeSectionY = newHeight
				if sectionIsVisible then
					TweenService:Create(Section, TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
						Size =  UDim2.new(1, -5, 0, SizeSectionY) 
					}):Play()
				end
			end)

			local sectionFunction = {}
			sectionFunction.IsStatusSection = isStatusSection

			function sectionFunction.CreateToggle(Setting, Callback)
				local Title = tostring(Setting.Title or "")
				local Desc = Setting.Desc
				local Default = Setting.Default
				if Default == nil then Default = false end
				local Callback = Callback or function() end

				local ToggleFrame = Instance.new("Frame")
				local TogFrame1 = Instance.new("Frame")
				local checkbox = Instance.new("ImageLabel")
				local check = Instance.new("ImageLabel")
				local ToggleDesc = Instance.new("TextLabel")
				local ToggleTitle = Instance.new("TextLabel")
				local ToggleBg = Instance.new("Frame")
				local ToggleCorner = Instance.new("UICorner")
				local ToggleButton = Instance.new("TextButton")
				local ToggleList = Instance.new("UIListLayout")

				ToggleFrame.Name = "ToggleFrame"
				ToggleFrame.Parent = Section
				ToggleFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleFrame.BackgroundTransparency = 1.000
				ToggleFrame.Position = UDim2.new(0, 0, 0.300000012, 0)
				ToggleFrame.Size = UDim2.new(1, 0 , 0, 0)
				ToggleFrame.AutomaticSize = Enum.AutomaticSize.Y

				TogFrame1.Name = "TogFrame1"
				TogFrame1.Parent = ToggleFrame
				TogFrame1.AnchorPoint = Vector2.new(0.5, 0.5)
				TogFrame1.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				TogFrame1.BackgroundTransparency = 1.000
				TogFrame1.Position = UDim2.new(0.5, 0, 0.5, 0)
				TogFrame1.Size = UDim2.new(1, -10, 0, 0)
				TogFrame1.AutomaticSize = Enum.AutomaticSize.Y

				checkbox.Name = "checkbox"
				checkbox.Parent = TogFrame1
				checkbox.AnchorPoint = Vector2.new(1, 0.5)
				checkbox.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				checkbox.BackgroundTransparency = 1.000
				checkbox.Position = UDim2.new(1, -5, 0.5, 3)
				checkbox.Size = UDim2.new(0, 25, 0, 25)
				checkbox.Image = "rbxassetid://4552505888"
				checkbox.ImageColor3 = cache.UIColor["Toggle Border Color"]

				check.Name = "check"
				check.Parent = checkbox
				check.AnchorPoint = Vector2.new(0.5, 0.5)
				check.BackgroundColor3 = Color3.fromRGB(200, 0, 255)
				check.BackgroundTransparency = 0
				check.Position = UDim2.new(0.5, 0, 0.5, 0)
				check.Size = UDim2.new(0,0,0,0)
				check.Image = ""
				check.ImageColor3 = cache.UIColor["Toggle Checked Color"]

				local cac = 5
				if Desc then
					cac = 0
					ToggleDesc.Name = "ToggleDesc"
					ToggleDesc.Parent = TogFrame1
					ToggleDesc.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
					ToggleDesc.BackgroundTransparency = 1.000
					ToggleDesc.Position = UDim2.new(0, 15, 0, 20)
					ToggleDesc.Size = UDim2.new(1, -50, 0, 0)
					ToggleDesc.Font = Enum.Font.GothamBlack
					ToggleDesc.Text = Desc
					ToggleDesc.TextSize = 13.000
					ToggleDesc.TextWrapped = true
					ToggleDesc.TextXAlignment = Enum.TextXAlignment.Left
					ToggleDesc.RichText = true
					ToggleDesc.AutomaticSize = Enum.AutomaticSize.Y
					ToggleDesc.TextColor3 = cache.UIColor["Toggle Desc Color"]
				else
					ToggleDesc.Text = ''
				end

				ToggleTitle.Name = "TextColor"
				ToggleTitle.Parent = TogFrame1
				ToggleTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleTitle.BackgroundTransparency = 1.000
				ToggleTitle.Position = UDim2.new(0, 10, 0, cac)
				ToggleTitle.Size = UDim2.new(1, -10, 0, 20)
				ToggleTitle.Font = Enum.Font.GothamBlack
				ToggleTitle.Text = Title
				ToggleTitle.TextSize = 14.000
				ToggleTitle.TextXAlignment = Enum.TextXAlignment.Left
				ToggleTitle.TextYAlignment = Enum.TextYAlignment.Center
				ToggleTitle.RichText = true
				ToggleTitle.AutomaticSize = Enum.AutomaticSize.Y
				ToggleTitle.TextColor3 = cache.UIColor["Text Color"]

				ToggleBg.Name = "Background1"
				ToggleBg.Parent = TogFrame1
				ToggleBg.Size = UDim2.new(1, 0, 1, 6)
				ToggleBg.ZIndex = 0
				ToggleBg.BackgroundColor3 = cache.UIColor["Background 1 Color"]
				ToggleBg.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

				ToggleCorner.CornerRadius = UDim.new(0, 4)
				ToggleCorner.Name = "ToggleCorner"
				ToggleCorner.Parent = ToggleBg

				ToggleButton.Name = "ToggleButton"
				ToggleButton.Parent = TogFrame1
				ToggleButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ToggleButton.BackgroundTransparency = 1.000
				ToggleButton.AnchorPoint = Vector2.new(1, 0.5)
				ToggleButton.Size = UDim2.new(0, 25, 0, 25)
				ToggleButton.Position = UDim2.new(1, -5, 0.5, 3)
				ToggleButton.Font = Enum.Font.SourceSans
				ToggleButton.Text = ""
				ToggleButton.TextColor3 = Color3.fromRGB(0, 0, 0)
				ToggleButton.TextSize = 14.000

				ToggleList.Name = "ToggleList"
				ToggleList.Parent = ToggleFrame
				ToggleList.HorizontalAlignment = Enum.HorizontalAlignment.Center
				ToggleList.SortOrder = Enum.SortOrder.LayoutOrder
				ToggleList.VerticalAlignment = Enum.VerticalAlignment.Center
				ToggleList.Padding = UDim.new(0, 5)
				local thua = Instance.new("UICorner", check)
				thua.CornerRadius = UDim.new(0, 2)
				local function ChangeStage(val)

					local csize = val and UDim2.new(1, -12, 1, -12) or UDim2.new(0,0,0,0)
					local pos = UDim2.new(.5,0,.5,0)
					local apos = Vector2.new(.5,.5)

					game.TweenService:Create(check,TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{Size = csize, Position = pos, AnchorPoint = apos}):Play()

					Callback(val)

				end

				if Callback then ChangeStage(Default) end 

				local toggleFunction = {}
				local optData

				function toggleFunction.SetStage(value, methodValue)
					if value == toggleFunction then value = methodValue end
					if type(value) ~= "boolean" or value == Default then return end
					Default = value
					optData.value = value
					ChangeStage(value)
				end
				toggleFunction.SetValue = toggleFunction.SetStage
				function toggleFunction.GetValue()
					return Default
				end

				optData = {
					name = Title,
					type = "toggle",
					value = Default,
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = toggleFunction
				}
				Library.Options[Title] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[Title] = optData
				end

				ToggleButton.MouseButton1Down:Connect(function()
					toggleFunction.SetStage(not Default)
				end)

				table.insert(cache.listfunction[Section], {Name = Title, Element = ToggleFrame})
				return toggleFunction
			end

			function sectionFunction.CreateButton(Setting, Callback)

				local Title = Setting.Title
				--table.insert(cache.listfunction[Section], {Type = "Button",Name = Title})
				local Callback = Callback or function() end

				local noguchi_1 = Instance.new("Frame", Section)

				noguchi_1.LayoutOrder = 0
				noguchi_1.BorderMode = Enum.BorderMode.Outline
				noguchi_1.Selectable = false
				noguchi_1.AnchorPoint = Vector2.new(0, 0)
				noguchi_1.AutomaticSize = Enum.AutomaticSize.None
				noguchi_1.Size = UDim2.new(1, 0, 0, 40)
				noguchi_1.Draggable = false
				noguchi_1.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_1.Style = Enum.FrameStyle.Custom
				noguchi_1.Transparency = 1
				noguchi_1.BackgroundTransparency = 1
				noguchi_1.SelectionOrder = 0
				noguchi_1.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_1.BackgroundColor3 = Color3.new(0.6392157077789307, 0.6352941393852234, 0.6470588445663452)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG
				local noguchi_2 = Instance.new("Frame", noguchi_1)

				noguchi_2.LayoutOrder = 0
				noguchi_2.BorderMode = Enum.BorderMode.Outline
				noguchi_2.Selectable = false
				noguchi_2.AnchorPoint = Vector2.new(0.5, 0.5)
				noguchi_2.AutomaticSize = Enum.AutomaticSize.None
				noguchi_2.Size = UDim2.new(1, -10, 1, 0)
				noguchi_2.Draggable = false
				noguchi_2.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_2.Style = Enum.FrameStyle.Custom
				noguchi_2.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_2.Transparency = cache.UIColor["Background 1 Transparency"]
				noguchi_2.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]
				noguchi_2.Position = UDim2.new(0.5, 0, 0.5, 0)
				noguchi_2.SelectionOrder = 0
				noguchi_2.BackgroundColor3 = cache.UIColor["Background 1 Color"]

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.UICorner
				local noguchi_3 = Instance.new("UICorner", noguchi_2)

				noguchi_3.CornerRadius = UDim.new(0, 10)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.RowHover
				local noguchi_4 = Instance.new("Frame", noguchi_2)

				noguchi_4.LayoutOrder = 0
				noguchi_4.BorderMode = Enum.BorderMode.Outline
				noguchi_4.Selectable = false
				noguchi_4.AnchorPoint = Vector2.new(0, 0)
				noguchi_4.ZIndex = 2
				noguchi_4.AutomaticSize = Enum.AutomaticSize.None
				noguchi_4.Draggable = false
				noguchi_4.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_4.Style = Enum.FrameStyle.Custom
				noguchi_4.Transparency = 1
				noguchi_4.BackgroundTransparency = 1
				noguchi_4.SelectionOrder = 0
				noguchi_4.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_4.BackgroundColor3 = cache.UIColor["Background 2 Color"]

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.RowHover.UICorner
				local noguchi_5 = Instance.new("UICorner", noguchi_4)

				noguchi_5.CornerRadius = UDim.new(0, 10)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.TextColor
				local noguchi_6 = Instance.new("TextLabel", noguchi_2)

				noguchi_6.LineHeight = 1
				noguchi_6.Active = false
				noguchi_6.TextStrokeTransparency = 0.8500000238418579
				noguchi_6.TextTruncate = Enum.TextTruncate.None
				noguchi_6.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_6.ZIndex = 1
				noguchi_6.BorderSizePixel = 1
				noguchi_6.Draggable = false
				noguchi_6.RichText = false
				noguchi_6.SelectionOrder = 0
				noguchi_6.BackgroundColor3 = Color3.new(0.6392157077789307, 0.6352941393852234, 0.6470588445663452)
				noguchi_6.BorderMode = Enum.BorderMode.Outline
				noguchi_6.TextStrokeColor3 = Color3.new(0, 0, 0)
				noguchi_6.AnchorPoint = Vector2.new(0, 0)
				noguchi_6.AutomaticSize = Enum.AutomaticSize.None
				noguchi_6.Size = UDim2.new(1, -110, 1, 0)
				noguchi_6.TextColor3 = Color3.new(0.9215686321258545, 0.9215686321258545, 0.9019607901573181)
				noguchi_6.ClipsDescendants = false
				noguchi_6.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_6.Text = Title
				noguchi_6.TextXAlignment = Enum.TextXAlignment.Left
				noguchi_6.LayoutOrder = 0
				noguchi_6.Rotation = 0
				noguchi_6.Font = Enum.Font.GothamBold
				noguchi_6.BackgroundTransparency = 1
				noguchi_6.Position = UDim2.new(0, 12, 0, 0)
				noguchi_6.Selectable = false
				noguchi_6.MaxVisibleGraphemes = -1
				noguchi_6.Visible = true
				noguchi_6.TextSize = 14
				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea
				local noguchi_7 = Instance.new("Frame", noguchi_2)

				noguchi_7.LayoutOrder = 0
				noguchi_7.BorderMode = Enum.BorderMode.Outline
				noguchi_7.Selectable = false
				noguchi_7.AnchorPoint = Vector2.new(1, 0.5)
				noguchi_7.AutomaticSize = Enum.AutomaticSize.None
				noguchi_7.Size = UDim2.new(0, 94, 0, 30)
				noguchi_7.Draggable = false
				noguchi_7.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_7.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_7.Transparency = 0
				noguchi_7.Style = Enum.FrameStyle.Custom
				noguchi_7.Position = UDim2.new(1, -8, 0.5, 0)
				noguchi_7.SelectionOrder = 0
				noguchi_7.BackgroundColor3 = Color3.fromRGB(195, 195, 195)
				noguchi_7.ClipsDescendants = true

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.UICorner
				local noguchi_8 = Instance.new("UICorner", noguchi_7)

				noguchi_8.CornerRadius = UDim.new(0, 12)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.UIGradient
				local noguchi_9 = Instance.new("UIGradient", noguchi_7)

				noguchi_9.Enabled = true
				noguchi_9.Color = ColorSequence.new{
					ColorSequenceKeypoint.new(0.000, Color3.fromRGB(225, 60, 255)),
					ColorSequenceKeypoint.new(0.400, Color3.fromRGB(201, 0, 255)),
					ColorSequenceKeypoint.new(0.600, Color3.fromRGB(175, 0, 235)),
					ColorSequenceKeypoint.new(1.000, Color3.fromRGB(145, 0, 210))
				}
				noguchi_9.Offset = Vector2.new(0, 0)
				noguchi_9.Rotation = 90

				-- UIScale cho hiệu ứng Hover phóng to (1.05x)
				local noguchi_scale = Instance.new("UIScale", noguchi_7)
				noguchi_scale.Scale = 1

				local scaleHover = TweenService:Create(noguchi_scale, TweenInfo.new(0.12, Enum.EasingStyle.Sine), { Scale = 1.05 })
				local scaleNormal = TweenService:Create(noguchi_scale, TweenInfo.new(0.12, Enum.EasingStyle.Sine), { Scale = 1 })

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.Button
				local noguchi_10 = Instance.new("TextButton", noguchi_7)

				noguchi_10.Visible = true
				noguchi_10.TextWrapped = false
				noguchi_10.LineHeight = 1
				noguchi_10.Active = true
				noguchi_10.TextStrokeTransparency = 0.85
				noguchi_10.TextTruncate = Enum.TextTruncate.None
				noguchi_10.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_10.ZIndex = 1
				noguchi_10.BorderSizePixel = 0
				noguchi_10.Draggable = false
				noguchi_10.RichText = false
				noguchi_10.AutoButtonColor = false
				noguchi_10.Transparency = 1
				noguchi_10.SelectionOrder = 0
				noguchi_10.TextYAlignment = Enum.TextYAlignment.Center
				noguchi_10.TextScaled = false
				noguchi_10.BackgroundColor3 = Color3.fromRGB(163, 162, 165)
				noguchi_10.BackgroundTransparency = 1
				noguchi_10.Selectable = true
				noguchi_10.AnchorPoint = Vector2.new(0, 0)
				noguchi_10.Style = Enum.ButtonStyle.Custom
				noguchi_10.Modal = false
				noguchi_10.Selected = false
				noguchi_10.AutomaticSize = Enum.AutomaticSize.None
				noguchi_10.Size = UDim2.new(1, 0, 1, 0)
				noguchi_10.TextXAlignment = Enum.TextXAlignment.Center
				noguchi_10.TextTransparency = 0
				noguchi_10.ClipsDescendants = false
				noguchi_10.BorderColor3 = Color3.new(0, 0, 0)
				noguchi_10.Text = "Click"
				noguchi_10.LayoutOrder = 0
				noguchi_10.TextStrokeColor3 = Color3.new(0, 0, 0)
				noguchi_10.Rotation = 0
				noguchi_10.Font = Enum.Font.GothamBold
				noguchi_10.Position = UDim2.new(0, 0, 0, 0)
				noguchi_10.TextSize = 13
				noguchi_10.MaxVisibleGraphemes = -1
				noguchi_10.TextColor3 = Color3.fromRGB(240, 240, 240)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.Frame (Vệt gương phản quang)
				local noguchi_11 = Instance.new("Frame", noguchi_7)

				noguchi_11.LayoutOrder = 0
				noguchi_11.BorderMode = Enum.BorderMode.Outline
				noguchi_11.Selectable = false
				noguchi_11.AnchorPoint = Vector2.new(0.5, 0)
				noguchi_11.ZIndex = 2
				noguchi_11.AutomaticSize = Enum.AutomaticSize.None
				noguchi_11.Size = UDim2.new(1, -6, 0, 10)
				noguchi_11.Draggable = false
				noguchi_11.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_11.Style = Enum.FrameStyle.Custom
				noguchi_11.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_11.Transparency = 0.80
				noguchi_11.BackgroundTransparency = 0.80
				noguchi_11.Position = UDim2.new(0.5, 0, 0, 2)
				noguchi_11.SelectionOrder = 0
				noguchi_11.BackgroundColor3 = Color3.new(1, 1, 1)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.Frame.UICorner
				local noguchi_12 = Instance.new("UICorner", noguchi_11)

				noguchi_12.CornerRadius = UDim.new(0, 10)

				-- CoreGui.Nousigi Hub GUI.Main.MainContainer.Concacontainer.Concacmain.MainPage.Page1.PageList.Misc Shop_Dot.Redeem Code_Row.RowBG.ClickArea.ImageLabel (Bóng mờ tím neon)
				local noguchi_13 = Instance.new("ImageLabel", noguchi_7)

				noguchi_13.LayoutOrder = 0
				noguchi_13.BorderMode = Enum.BorderMode.Outline
				noguchi_13.SliceCenter = Rect.new(24, 24, 276, 276)
				noguchi_13.Active = false
				noguchi_13.Selectable = false
				noguchi_13.Visible = true
				noguchi_13.ImageTransparency = 0.65
				noguchi_13.ImageColor3 = Color3.fromRGB(180, 0, 255)
				noguchi_13.AnchorPoint = Vector2.new(0.5, 0.5)
				noguchi_13.Image = "rbxassetid://5028857084"
				noguchi_13.ImageRectOffset = Vector2.new(0, 0)
				noguchi_13.ImageRectSize = Vector2.new(0, 0)
				noguchi_13.ZIndex = 0
				noguchi_13.AutomaticSize = Enum.AutomaticSize.None
				noguchi_13.Size = UDim2.new(1, 14, 1, 14)
				noguchi_13.Draggable = false
				noguchi_13.ScaleType = Enum.ScaleType.Slice
				noguchi_13.BorderColor3 = Color3.new(0.10588235408067703, 0.16470588743686676, 0.2078431397676468)
				noguchi_13.SizeConstraint = Enum.SizeConstraint.RelativeXY
				noguchi_13.SelectionOrder = 0
				noguchi_13.ClipsDescendants = false
				noguchi_13.Rotation = 0
				noguchi_13.Transparency = 1
				noguchi_13.BackgroundTransparency = 1
				noguchi_13.Position = UDim2.new(0.5, 0, 0.5, 0)
				noguchi_13.SliceScale = 1
				noguchi_13.BorderSizePixel = 0
				noguchi_13.BackgroundColor3 = Color3.new(0.6392157077789307, 0.6352941393852234, 0.6470588445663452)

				-- Tương tác chuột Hover
				noguchi_10.MouseEnter:Connect(function()
					scaleHover:Play()
				end)

				noguchi_10.MouseLeave:Connect(function()
					scaleNormal:Play()
				end)

				-- Tương tác chuột Click: Hiệu ứng sóng loang Ripple bo góc
				noguchi_10.MouseButton1Down:Connect(function()
					local ripple = Instance.new("Frame")
					ripple.AnchorPoint = Vector2.new(0.5, 0.5)
					ripple.Position = UDim2.new(0.5, 0, 0.5, 0)
					ripple.Size = UDim2.new(0, 0, 0, 0)
					ripple.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
					ripple.BackgroundTransparency = 0.6
					ripple.ZIndex = 20
					ripple.Parent = noguchi_7

					local rippleCorner = Instance.new("UICorner")
					rippleCorner.CornerRadius = noguchi_8.CornerRadius
					rippleCorner.Parent = ripple

					local rippleTween = TweenService:Create(
						ripple,
						TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
						{
							Size = UDim2.new(1, 0, 1, 0),
							BackgroundTransparency = 1,
							Position = UDim2.new(0.5, 0, 0.5, 0)
						}
					)
					rippleTween:Play()
					rippleTween.Completed:Connect(function()
						ripple:Destroy()
					end)

					Callback()
				end)

				local optData = {
					name = Title,
					type = "button",
					value = Title,
					text = Title,
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = noguchi_1
				}
				Library.Options[Title] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[Title] = optData
				end

				table.insert(cache.listfunction[Section], {Name = Title, Element = noguchi_1})
				return noguchi_1
			end

			function sectionFunction.CreateLabel(Setting, Setting2)
				local opt = Setting
				if type(Setting) == "table" and (Setting == sectionFunction or Setting.CreateLabel or Setting.CreateToggle) and Setting2 ~= nil then
					opt = Setting2
				end
				local Title = type(opt) == "table" and (opt.Title or opt.Text or opt.Name or "") or tostring(opt or "")
				local customFont = type(opt) == "table" and opt.Font
				local customSize = type(opt) == "table" and opt.TextSize

				local LabelFrame = Instance.new("Frame")
				local LabelBG = Instance.new("Frame")
				local LabelCorner = Instance.new("UICorner")
				local LabelTitle = Instance.new("TextLabel")

				LabelFrame.Name = "LabelFrame"
				LabelFrame.Parent = Section
				LabelFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				LabelFrame.BackgroundTransparency = 1.000
				LabelFrame.Position = UDim2.new(0, 0, 0, 0)
				LabelFrame.Size = UDim2.new(1, 0, 0, 0)
				LabelFrame.AutomaticSize = Enum.AutomaticSize.Y

				LabelBG.Name = "LabelBG"
				LabelBG.Parent = LabelFrame
				LabelBG.AnchorPoint = Vector2.new(0.5, 0)
				LabelBG.Position = UDim2.new(0.5, 0, 0, 0)
				LabelBG.Size = UDim2.new(1, -10, 0, -10)
				LabelBG.BackgroundColor3 = cache.UIColor["Background 2 Color"]
				LabelBG.AutomaticSize = Enum.AutomaticSize.Y
				LabelBG.BackgroundTransparency = 0.25

				LabelCorner.CornerRadius = UDim.new(0, 6)
				LabelCorner.Name = "LabelCorner"
				LabelCorner.Parent = LabelBG

				LabelTitle.Name = "TextColor"
				LabelTitle.Parent = LabelBG
				LabelTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				LabelTitle.BackgroundTransparency = 1.000
				LabelTitle.Position = UDim2.new(0, 12, 0, 6)
				LabelTitle.Size = UDim2.new(1, -24, 1, -12)
				LabelTitle.Font = customFont or Enum.Font.GothamMedium
				LabelTitle.Text = Title
				LabelTitle.TextSize = customSize or 14
				LabelTitle.TextXAlignment = Enum.TextXAlignment.Left
				LabelTitle.AutomaticSize = Enum.AutomaticSize.Y
				LabelTitle.TextWrapped = true
				LabelTitle.TextColor3 = Color3.fromRGB(240, 240, 230)
				LabelTitle.TextStrokeTransparency = 0.8500000238418579
				LabelTitle.RichText = true
				local labelFunction = {}

				function labelFunction.SetText(a1, a2)
					local text = (a2 ~= nil) and a2 or a1
					LabelTitle.Text = tostring(text or "")
				end
				labelFunction.Set = labelFunction.SetText
				labelFunction.SetValue = labelFunction.SetText

				function labelFunction.GetText()
					return LabelTitle.Text
			end

				function labelFunction.SetColor(a1, a2)
					local color = (typeof(a2) == "Color3") and a2 or a1
					if typeof(color) == "Color3" then
						LabelTitle.TextColor3 = color
					end
				end

				local optData = {
					name = Title,
					type = "textlabel",
					text = Title,
					value = Title,
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = labelFunction
				}
				Library.Options[Title] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[Title] = optData
				end

				table.insert(cache.listfunction[Section], {Name = Title, Element = LabelFrame})
				return labelFunction
			end
			sectionFunction.AddLabel = sectionFunction.CreateLabel

			function sectionFunction.CreateDropdown(Setting, Callback)

				local Title = tostring(Setting.Title)

				local List = Setting.List
				local Search = Setting.Search or false
				local Selected = Setting.Selected or false
				local Slider = Setting.Slider or false

				local Default = Setting.Default
				local Callback = Callback or function() end
				local IndexTable = Setting.IndexTable
				local pairs = Setting.SortPairs or pairs

				local DropdownFrame = Instance.new("Frame")
				local Dropdownbg = Instance.new("Frame")
				local Dropdowncorner = Instance.new("UICorner")
				local Topdrop = Instance.new("Frame")
				local UICorner = Instance.new("UICorner")
				local ImgDrop = Instance.new("ImageLabel")
				local DropdownButton = Instance.new("TextButton")
				local Dropdownlisttt = Instance.new("Frame")
				local DropdownScroll = Instance.new("ScrollingFrame")
				local ScrollContainer = Instance.new("Frame")
				local ScrollContainerList = Instance.new("UIListLayout")


				local dropdownLeave = false


				local Dropdowntitle; 
				if Search then 
					Dropdowntitle = Instance.new("TextBox")
				else
					Dropdowntitle = Instance.new("TextLabel")
				end


				DropdownFrame.Name = Title.."DropdownFrame"
				DropdownFrame.Parent = Section
				DropdownFrame.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownFrame.BackgroundTransparency = 1.000
				DropdownFrame.Position = UDim2.new(0, 0, 0.473684222, 0)
				DropdownFrame.Size = UDim2.new(1, 0, 0, 25)

				Dropdownbg.Name = "Background1"
				Dropdownbg.Parent = DropdownFrame
				Dropdownbg.AnchorPoint = Vector2.new(0.5, 0.5)
				Dropdownbg.Position = UDim2.new(0.5, 0, 0.5, 0)
				Dropdownbg.Size = UDim2.new(1, -10, 1, 0)
				Dropdownbg.ClipsDescendants = true
				Dropdownbg.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
				Dropdownbg.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]
				Dropdowncorner.CornerRadius = UDim.new(0, 4)
				Dropdowncorner.Name = "Dropdowncorner"
				Dropdowncorner.Parent = Dropdownbg

				Topdrop.Name = "Background2"
				Topdrop.Parent = Dropdownbg
				Topdrop.Size = UDim2.new(1, 0, 0, 25)
				Topdrop.BackgroundColor3 = Color3.fromRGB(38, 38, 46)
				Topdrop.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]
				UICorner.CornerRadius = UDim.new(0, 4)
				UICorner.Parent = Topdrop

				Dropdowntitle.Name = "TextColorPlaceholder"
				Dropdowntitle.Parent = Topdrop
				Dropdowntitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Dropdowntitle.BackgroundTransparency = 1.000
				Dropdowntitle.Position = UDim2.new(0, 10, 0, 0)
				Dropdowntitle.Size = UDim2.new(1, -40, 1, 0)
				Dropdowntitle.Font = Enum.Font.GothamBlack
				Dropdowntitle.Text = ''
				Dropdowntitle.TextSize = 14.000
				Dropdowntitle.TextXAlignment = Enum.TextXAlignment.Left
				Dropdowntitle.ClipsDescendants = true
				local Sel = Instance.new("StringValue",Dropdowntitle)
				Sel.Value = ""
				if Default and table.find(List,Default) then 
					Sel.Value = Default
				end
				if not Selected then
					if Search then
						Dropdowntitle.PlaceholderColor3 = cache.UIColor["Placeholder Text Color"]
						Dropdowntitle.PlaceholderText = Title..': '..tostring(Default or ""); 
					else
						Dropdowntitle.Text = Title..': '..tostring(Default or ""); 
					end
				else
					if Search then
						Dropdowntitle.PlaceholderColor3 = cache.UIColor["Placeholder Text Color"]
						Dropdowntitle.PlaceholderText = Title..': '..tostring(Default or ""); 
					else
						Dropdowntitle.Text = Title..': '..tostring(Default or ""); 
					end
				end
				Dropdowntitle.TextColor3 = cache.UIColor["Text Color"]

				ImgDrop.Name = "ImgDrop"
				ImgDrop.Parent = Topdrop
				ImgDrop.AnchorPoint = Vector2.new(1, 0.5)
				ImgDrop.BackgroundTransparency = 1.000
				ImgDrop.BorderColor3 = Color3.fromRGB(27, 42, 53)
				ImgDrop.Position = UDim2.new(1, -6, 0.5, 0)
				ImgDrop.Size = UDim2.new(0, 15, 0, 15)
				ImgDrop.Image = "rbxassetid://6954383209"
				ImgDrop.ImageColor3 = cache.UIColor["Dropdown Icon Color"]

				DropdownButton.Name = "DropdownButton"
				DropdownButton.Parent = Topdrop
				DropdownButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownButton.BackgroundTransparency = 1.000
				DropdownButton.Size = Search and UDim2.new(0,30,0,30) or UDim2.new(1, 0, 1 ,0)
				DropdownButton.Position = Search and UDim2.new(1, -35, 0, 0) or UDim2.new(0 ,0 ,0 ,0)
				DropdownButton.Font = Enum.Font.GothamBold
				DropdownButton.Text = ""
				DropdownButton.TextColor3 = Color3.fromRGB(230, 230, 230)
				DropdownButton.TextSize = 14.000

				Dropdownlisttt.Name = "Dropdownlisttt"
				Dropdownlisttt.Parent = Dropdownbg
				Dropdownlisttt.BackgroundTransparency = 1.000
				Dropdownlisttt.BorderSizePixel = 0
				Dropdownlisttt.Position = UDim2.new(0, 0, 0, 25)
				Dropdownlisttt.Size = UDim2.new(1, 0, 0, 25)
				Dropdownlisttt.BackgroundColor3 = Color3.fromRGB(230, 230, 230)

				DropdownScroll.Name = "DropdownScroll"
				DropdownScroll.Parent = Dropdownlisttt
				DropdownScroll.Active = true
				DropdownScroll.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				DropdownScroll.BackgroundTransparency = 1.000
				DropdownScroll.BorderSizePixel = 0
				DropdownScroll.Size = UDim2.new(1, 0, 1, 0)
				DropdownScroll.BottomImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
				DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
				DropdownScroll.ScrollBarThickness = 5
				DropdownScroll.TopImage = "rbxasset://textures/ui/Scroll/scroll-middle.png"
				DropdownScroll.ScrollingEnabled = true
				DropdownScroll.VerticalScrollBarInset = Enum.ScrollBarInset.Always

				ScrollContainer.Name = "ScrollContainer"
				ScrollContainer.Parent = DropdownScroll
				ScrollContainer.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				ScrollContainer.BackgroundTransparency = 1.000
				ScrollContainer.Position = UDim2.new(0, 5, 0, 5)
				ScrollContainer.Size = UDim2.new(1, -15, 1, -5)

				ScrollContainerList.Name = "ScrollContainerList"
				ScrollContainerList.Parent = ScrollContainer
				ScrollContainerList.SortOrder = Enum.SortOrder.LayoutOrder
				ScrollContainerList.Padding = UDim.new(0, 5)

				ScrollContainerList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
					DropdownScroll.CanvasSize = UDim2.new(0, 0, 0, 10 + ScrollContainerList.AbsoluteContentSize.Y + 5)
				end)

				local isbusy = false

				local ListNew = List
				local renderedValues
				local selectedRows = {}
				local highlighted = Sel.Value

				local function filterRows()
					if not Search then return end
					local query = Dropdowntitle.Text:lower()
					for _, row in ipairs(ScrollContainer:GetChildren()) do
						if row:IsA("Frame") then
							row.Visible = row.Name:find(query, 1, true) ~= nil
						end
					end
				end

				local function styleSelection(value, selected)
					local rows = selectedRows[value]
					if not rows then return end
					for _, row in ipairs(rows) do
						row.frame.LayoutOrder = selected and 0 or 1
						row.background.BackgroundTransparency = selected and 0.5 or 1
						row.background.BackgroundColor3 = selected and cache.UIColor["Dropdown Selected Check Color"]
							or Color3.fromRGB(255, 255, 255)
					end
				end

				local function updateSelection()
					if highlighted == Sel.Value then return end
					styleSelection(highlighted, false)
					highlighted = Sel.Value
					styleSelection(highlighted, true)
				end

				local function refreshlist(SortPairs)
					pairs = SortPairs or pairs
					for _, row in ipairs(ScrollContainer:GetChildren()) do
						if row:IsA("Frame") then row:Destroy() end
					end
					table.clear(selectedRows)
					renderedValues = table.clone(ListNew)
					highlighted = Sel.Value

					if Selected then 

						for i,v in pairs (ListNew) do

							local SampleItem = Instance.new("Frame")
							local SampleItemCorner = Instance.new("UICorner")
							local SampleItemBG = Instance.new("Frame")
							local SampleItemBGCorner = Instance.new("UICorner")
							local SampleItemTitle = Instance.new("TextLabel")
							local SampleItemCheck = Instance.new("ImageButton")
							local SampleItemButton = Instance.new("TextButton")


							SampleItem.Name = string.lower(i)
							SampleItem.Parent = ScrollContainer
							SampleItem.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
							SampleItem.BackgroundTransparency = 1.000
							SampleItem.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItem.LayoutOrder = 1
							SampleItem.Position = UDim2.new(0, 0, 0.208333328, 0)
							SampleItem.Size = UDim2.new(1, 0, 0, 25)

							SampleItemCorner.CornerRadius = UDim.new(0, 4)
							SampleItemCorner.Name = "SampleItemCorner"
							SampleItemCorner.Parent = SampleItem

							SampleItemBG.Name = "SampleItemBG"
							SampleItemBG.Parent = SampleItem
							SampleItemBG.AnchorPoint = Vector2.new(0.5, 0.5)
							SampleItemBG.BackgroundColor3 = v and cache.UIColor["Dropdown Selected Check Color"] or Color3.fromRGB(255, 255, 255)
							SampleItemBG.BackgroundTransparency = v and .5 or 1
							SampleItemBG.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItemBG.Position = UDim2.new(0.5, 0, 0.5, 0)
							SampleItemBG.Size = UDim2.new(1, 0, 1, 0)

							SampleItemBGCorner.CornerRadius = UDim.new(0, 4)
							SampleItemBGCorner.Name = "SampleItemBGCorner"
							SampleItemBGCorner.Parent = SampleItemBG

							SampleItemTitle.Name = "SampleItemTitle"
							SampleItemTitle.Parent = SampleItemBG
							SampleItemTitle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemTitle.BackgroundTransparency = 1.000
							SampleItemTitle.BorderColor3 = Color3.fromRGB(27, 42, 53)
							SampleItemTitle.Position = UDim2.new(0, 10, 0, 0)
							SampleItemTitle.Size = UDim2.new(1, -40, 0, 25)
							SampleItemTitle.Font = Enum.Font.GothamBlack
							SampleItemTitle.Text = i
							SampleItemTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemTitle.TextSize = 14.000
							SampleItemTitle.TextStrokeTransparency = 0.500
							SampleItemTitle.TextXAlignment = Enum.TextXAlignment.Left

							SampleItemCheck.Name = "SampleItemCheck"
							SampleItemCheck.Parent = SampleItemBG
							SampleItemCheck.AnchorPoint = Vector2.new(1, 0.5)
							SampleItemCheck.BackgroundTransparency = 1.000
							SampleItemCheck.Position = UDim2.new(1, 0, 0.5, 0)
							SampleItemCheck.Size = UDim2.new(0, 25, 0, 25)
							SampleItemCheck.ZIndex = 2
							SampleItemCheck.Image = "rbxassetid://3926305904"
							SampleItemCheck.ImageColor3 = cache.UIColor["Dropdown Selected Check Color"]
							SampleItemCheck.ImageRectOffset = Vector2.new(312, 4)
							SampleItemCheck.ImageRectSize = Vector2.new(24, 24)
							SampleItemCheck.ImageTransparency = v and 0 or 1

							SampleItemButton.Name = "SampleItemButton"
							SampleItemButton.Parent = SampleItem
							SampleItemButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
							SampleItemButton.BackgroundTransparency = 1.000
							SampleItemButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
							SampleItemButton.BorderSizePixel = 0
							SampleItemButton.Size = UDim2.new(1, 0, 1, 0)
							SampleItemButton.Font = Enum.Font.SourceSans
							SampleItemButton.TextColor3 = cache.UIColor["Text Color"]
							SampleItemButton.TextSize = 14.000
							SampleItemButton.TextTransparency = 1.000

							SampleItemButton.MouseEnter:Connect(function()
								if v then return end
								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundColor3 = Color3.fromRGB(255, 255, 255)
									}
								):Play()

								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundTransparency = .7
									}
								):Play()
							end)

							SampleItemButton.MouseLeave:Connect(function()
								if v then return end
								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundColor3 = Color3.fromRGB(255, 255, 255)
									}
								):Play()

								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundTransparency = 1
									}
								):Play()
							end)

							SampleItemButton.MouseButton1Click:Connect(function()
								v = not v 
								TweenService:Create(
									SampleItemCheck,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										ImageTransparency = v and 0 or 1
									}
								):Play()

								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundColor3 = v and cache.UIColor["Dropdown Selected Check Color"] or Color3.fromRGB(255, 255, 255)
									}
								):Play()

								TweenService:Create(
									SampleItemBG,
									TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
										BackgroundTransparency = v and .5 or 1
									}
								):Play()

								if Callback then
									Callback(i,v)
									ListNew[i] = v
									renderedValues[i] = v
								end


								if Search then
									Dropdowntitle.PlaceholderText = Title..': '
								else
									Dropdowntitle.Text = Title..': '
								end

							end)

						end

					elseif Slider then
						for i,v in pairs(ListNew) do

							local TitleText = tostring(v.Title) or ""
							local minValue = tonumber(v.Min) or 0
							local maxValue = math.max(minValue, tonumber(v.Max) or 100)
							local Precise = v.Precise or false
							local DefaultValue = tonumber(v.Default) or minValue


							local SliderFrame = Instance.new("Frame")
							local SliderCorner = Instance.new("UICorner")
							local SliderBG = Instance.new("Frame")
							local SliderBGCorner = Instance.new("UICorner")
							local SliderTitle = Instance.new("TextLabel")
							local SliderBar = Instance.new("Frame")
							local SliderButton = Instance.new("TextButton")
							local SliderBarCorner = Instance.new("UICorner")
							local Bar = Instance.new("Frame")
							local BarCorner = Instance.new("UICorner")
							local Sliderboxframe = Instance.new("Frame")
							local Sliderbox = Instance.new("UICorner")
							local Sliderbox_2 = Instance.new("TextBox")

							SliderFrame.Name = string.lower(v['Title'])
							SliderFrame.Parent = ScrollContainer
							SliderFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
							SliderFrame.BackgroundTransparency = 1.000
							SliderFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
							SliderFrame.Size = UDim2.new(1, 0, 0, 50)

							SliderCorner.CornerRadius = UDim.new(0, 4)
							SliderCorner.Name = "SliderCorner"
							SliderCorner.Parent = SliderFrame

							SliderBG.Name = "Background1"
							SliderBG.Parent = SliderFrame
							SliderBG.AnchorPoint = Vector2.new(0.5, 0.5)
							SliderBG.Position = UDim2.new(0.5, 0, 0.5, 0)
							SliderBG.Size = UDim2.new(1, -10, 1, 0)
							SliderBG.BackgroundColor3 = cache.UIColor["Background 1 Color"]
							SliderBG.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

							SliderBGCorner.CornerRadius = UDim.new(0, 4)
							SliderBGCorner.Name = "SliderBGCorner"
							SliderBGCorner.Parent = SliderBG

							SliderTitle.Name = "TextColor"
							SliderTitle.Parent = SliderBG
							SliderTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							SliderTitle.BackgroundTransparency = 1.000
							SliderTitle.Position = UDim2.new(0, 10, 0, 0)
							SliderTitle.Size = UDim2.new(1, -10, 0, 25)
							SliderTitle.Font = Enum.Font.GothamBlack
							SliderTitle.Text = TitleText
							SliderTitle.TextSize = 14.000
							SliderTitle.TextXAlignment = Enum.TextXAlignment.Left
							SliderTitle.TextColor3 = cache.UIColor["Text Color"]

							SliderBar.Name = "SliderBar"
							SliderBar.Parent = SliderFrame
							SliderBar.AnchorPoint = Vector2.new(.5, 0.5)
							SliderBar.Position = UDim2.new(.5, 0, 0.5, 14)
							SliderBar.Size = UDim2.new(1, -20, 0, 6)
							SliderBar.BackgroundColor3 = cache.UIColor["Background 2 Color"]

							SliderButton.Name = "SliderButton "
							SliderButton.Parent = SliderBar
							SliderButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							SliderButton.BackgroundTransparency = 1.000
							SliderButton.Size = UDim2.new(1, 0, 1, 0)
							SliderButton.Font = Enum.Font.GothamBold
							SliderButton.Text = ""
							SliderButton.TextColor3 = Color3.fromRGB(230, 230, 230)
							SliderButton.TextSize = 14.000

							SliderBarCorner.CornerRadius = UDim.new(1, 0)
							SliderBarCorner.Name = "SliderBarCorner"
							SliderBarCorner.Parent = SliderBar

							Bar.Name = "Bar"
							Bar.BorderSizePixel = 0
							Bar.Parent = SliderBar
							Bar.Size = UDim2.new(0, 0, 1, 0)
							Bar.BackgroundColor3 = cache.UIColor["Slider Line Color"]

							BarCorner.CornerRadius = UDim.new(1, 0)
							BarCorner.Name = "BarCorner"
							BarCorner.Parent = Bar

							Sliderboxframe.Name = "Background2"
							Sliderboxframe.Parent = SliderFrame
							Sliderboxframe.AnchorPoint = Vector2.new(1, 0)
							Sliderboxframe.Position = UDim2.new(1, -10, 0, 5)
							Sliderboxframe.Size = UDim2.new(0, 150, 0, 25)
							Sliderboxframe.BackgroundColor3 = cache.UIColor["Background 2 Color"]

							Sliderbox.CornerRadius = UDim.new(0, 4)
							Sliderbox.Name = "Sliderbox"
							Sliderbox.Parent = Sliderboxframe

							Sliderbox_2.Name = "TextColor"
							Sliderbox_2.Parent = Sliderboxframe
							Sliderbox_2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
							Sliderbox_2.BackgroundTransparency = 1.000
							Sliderbox_2.Size = UDim2.new(1, 0, 1, 0)
							Sliderbox_2.Font = Enum.Font.GothamBold
							Sliderbox_2.Text = ""
							Sliderbox_2.TextSize = 14.000
							Sliderbox_2.TextColor3 = cache.UIColor["Text Color"]

							SliderButton.MouseEnter:Connect(function()
								TweenService:Create(Bar,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundColor3 = cache.UIColor["Slider Highlight Color"]}):Play()
							end)

							SliderButton.MouseLeave:Connect(function()
								TweenService:Create(Bar,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundColor3 = cache.UIColor["Slider Line Color"]}):Play()
							end)

							local callBackAndSetText = function(val)
								Sliderbox_2.Text = tostring(val)
								setSliderFill(Bar, val, minValue, maxValue)
								ListNew[i].Default = val
								Callback(i,v)
							end

							if DefaultValue then 
								if DefaultValue <= minValue then DefaultValue = minValue elseif DefaultValue >= maxValue then DefaultValue = maxValue end
								callBackAndSetText(DefaultValue)
							end
							local function GetSliderValue(value)
								local number = tonumber(value)
								if not number or number ~= number then
									Sliderbox_2.Text = tostring(ListNew[i].Default or minValue)
									return
								end
								callBackAndSetText(math.clamp(number, minValue, maxValue))
							end
							bindSliderDrag(SliderFrame, SliderButton, SliderBar, minValue, maxValue, Precise, GetSliderValue)

							Sliderbox_2.FocusLost:Connect(function()
								GetSliderValue(Sliderbox_2.Text)
							end)

						end
					else

						for i,v in pairs (ListNew) do		
							if typeof(v) == "string" then
								local SampleItem = Instance.new("Frame")
								local SampleItemCorner = Instance.new("UICorner")
								local SampleItemBG = Instance.new("Frame")
								local SampleItemBGCorner = Instance.new("UICorner")
								local SampleItemTitle = Instance.new("TextLabel")
								local SampleItemCheck = Instance.new("ImageButton")
								local SampleItemButton = Instance.new("TextButton")


								SampleItem.Name = string.lower(v)
								SampleItem.Parent = ScrollContainer
								SampleItem.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
								SampleItem.BackgroundTransparency = 1.000
								SampleItem.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItem.LayoutOrder = 1
								SampleItem.Position = UDim2.new(0, 0, 0.208333328, 0)
								SampleItem.Size = UDim2.new(1, 0, 0, 25)

								SampleItemCorner.CornerRadius = UDim.new(0, 4)
								SampleItemCorner.Name = "SampleItemCorner"
								SampleItemCorner.Parent = SampleItem

								SampleItemBG.Name = "SampleItemBG"
								SampleItemBG.Parent = SampleItem
								SampleItemBG.AnchorPoint = Vector2.new(0.5, 0.5)
								SampleItemBG.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemBG.BackgroundTransparency = 1
								SampleItemBG.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItemBG.Position = UDim2.new(0.5, 0, 0.5, 0)
								SampleItemBG.Size = UDim2.new(1, 0, 1, 0)

								SampleItemBGCorner.CornerRadius = UDim.new(0, 4)
								SampleItemBGCorner.Name = "SampleItemBGCorner"
								SampleItemBGCorner.Parent = SampleItemBG

								SampleItemTitle.Name = "SampleItemTitle"
								SampleItemTitle.Parent = SampleItemBG
								SampleItemTitle.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemTitle.BackgroundTransparency = 1.000
								SampleItemTitle.BorderColor3 = Color3.fromRGB(27, 42, 53)
								SampleItemTitle.Position = UDim2.new(0, 10, 0, 0)
								SampleItemTitle.Size = UDim2.new(1, -40, 0, 25)
								SampleItemTitle.Font = Enum.Font.GothamBlack
								SampleItemTitle.Text = v
								SampleItemTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemTitle.TextSize = 14.000
								SampleItemTitle.TextStrokeTransparency = 0.500
								SampleItemTitle.TextXAlignment = Enum.TextXAlignment.Left

								SampleItemCheck.Name = "SampleItemCheck"
								SampleItemCheck.Parent = SampleItemBG
								SampleItemCheck.AnchorPoint = Vector2.new(1, 0.5)
								SampleItemCheck.BackgroundTransparency = 1.000
								SampleItemCheck.Position = UDim2.new(1, 0, 0.5, 0)
								SampleItemCheck.Size = UDim2.new(0, 25, 0, 25)
								SampleItemCheck.ZIndex = 2
								SampleItemCheck.Image = "rbxassetid://3926305904"
								SampleItemCheck.ImageColor3 = cache.UIColor["Dropdown Selected Check Color"]
								SampleItemCheck.ImageRectOffset = Vector2.new(312, 4)
								SampleItemCheck.ImageRectSize = Vector2.new(24, 24)
								SampleItemCheck.ImageTransparency = 1

								SampleItemButton.Name = "SampleItemButton"
								SampleItemButton.Parent = SampleItem
								SampleItemButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
								SampleItemButton.BackgroundTransparency = 1.000
								SampleItemButton.BorderColor3 = Color3.fromRGB(0, 0, 0)
								SampleItemButton.BorderSizePixel = 0
								SampleItemButton.Size = UDim2.new(1, 0, 1, 0)
								SampleItemButton.Font = Enum.Font.SourceSans
								SampleItemButton.TextColor3 = cache.UIColor["Text Color"]
								SampleItemButton.TextSize = 14.000
								SampleItemButton.TextTransparency = 1.000

								SampleItemButton.MouseEnter:Connect(function()
									if Sel.Value == v then return end
									TweenService:Create(
										SampleItemBG,
										TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
											BackgroundColor3 = Color3.fromRGB(255, 255, 255)
										}
									):Play()

									TweenService:Create(
										SampleItemBG,
										TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
											BackgroundTransparency = .7
										}
									):Play()
								end)

								SampleItemButton.MouseLeave:Connect(function()
									if Sel.Value == v then return end
									TweenService:Create(
										SampleItemBG,
										TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
											BackgroundColor3 = Color3.fromRGB(255, 255, 255)
										}
									):Play()

									TweenService:Create(
										SampleItemBG,
										TweenInfo.new(cache.UIColor["Tween Animation 1 Speed"]),{
											BackgroundTransparency = 1
										}
									):Play()
								end)

								SampleItemButton.MouseButton1Click:Connect(function()
									Sel.Value = v
									updateSelection()
									if Search then
										Dropdowntitle.PlaceholderText = Title .. ": " .. v
									else
										Dropdowntitle.Text = Title .. ": " .. v
									end
									Callback(v)
									if Search then Dropdowntitle.Text = "" end
								end)
								selectedRows[v] = selectedRows[v] or {}
								table.insert(selectedRows[v], {frame = SampleItem, background = SampleItemBG})
							end
						end
						styleSelection(Sel.Value, true)
					end

					filterRows()
				end

				local function ensureRows()
					if renderedValues then
						local unchanged = true
						for key, value in next, ListNew do
							if renderedValues[key] ~= value then unchanged = false break end
						end
						if unchanged then
							for key in next, renderedValues do
								if ListNew[key] == nil then unchanged = false break end
							end
						end
						if unchanged then return end
					end
					refreshlist()
				end

				if Search then
					Dropdowntitle:GetPropertyChangedSignal("Text"):Connect(filterRows)
				end

				if typeof(Default) ~= 'table' then
					Callback(Default)
					if Search then
						Dropdowntitle.PlaceholderText = Title..': '..tostring(Default or "")
					else
						Dropdowntitle.Text = Title..': '..tostring(Default or "")
					end
				elseif Slider then
					Dropdowntitle.Text = ''
					Dropdowntitle.PlaceholderText = Title..': '
				elseif Selected then
					if Search then
						Dropdowntitle.PlaceholderText = Title..': '
					else
						Dropdowntitle.Text = Title..': '
					end
				end

				DropdownButton.MouseButton1Click:Connect(function()
					isbusy = not isbusy
					if isbusy then ensureRows() end
					local listsize = isbusy and UDim2.new(1, 0,0, 170) or UDim2.new(1, 0,0, 0)
					local mainsize = isbusy and UDim2.new(1, 0,0, 200) or UDim2.new(1, 0,0, 25)
					local DropCRotation = isbusy and 90 or 0

					TweenService:Create(Dropdownlisttt,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Size = listsize}):Play()
					TweenService:Create(DropdownFrame,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Size = mainsize}):Play()
					TweenService:Create(ImgDrop,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Rotation = DropCRotation}):Play()

				end)


				local dropdownFunction = {rf=refreshlist}

				function dropdownFunction:ClearText(v)
					if not Selected then
						if Search then
							Dropdowntitle.PlaceholderText = Title..': ' .. (v or "")
						else
							Dropdowntitle.Text = Title..': ' .. (v or "")
						end
					else
						Dropdowntitle.Text = Title..': ' .. (v or "")
					end
				end

				function dropdownFunction:GetNewList(List)
					Sel.Value = ""
					--refreshlist()
					isbusy = false
					local listsize = isbusy and UDim2.new(1, 0,0, 170) or UDim2.new(1, 0,0, 0)
					local mainsize = isbusy and UDim2.new(1, 0,0, 200) or UDim2.new(1, 0,0, 25)
					local DropCRotation = isbusy and 90 or 0

					TweenService:Create(Dropdownlisttt,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Size = listsize}):Play()
					TweenService:Create(DropdownFrame,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Size = mainsize}):Play()
					TweenService:Create(ImgDrop,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{Rotation = DropCRotation}):Play()

					ListNew = List
					if Search then Dropdowntitle.Text = "" end
					refreshlist()
					if Search then
						Dropdowntitle.PlaceholderText = Title..': '
					else
						Dropdowntitle.Text = Title..': '
					end

				end

				function dropdownFunction:GetValue()
					if not Selected then
						return Sel.Value
					else
						local result = {}
						if type(ListNew) == "table" then
							for key, val in pairs(ListNew) do
								if val == true then
									table.insert(result, key)
								end
							end
						end
						return result
					end
				end
				dropdownFunction.GetValue = dropdownFunction.GetValue

				function dropdownFunction.SetValue(val)
					if not Selected then
						Sel.Value = tostring(val)
						updateSelection()
						if Search then
							Dropdowntitle.PlaceholderText = Title .. ": " .. tostring(val)
						else
							Dropdowntitle.Text = Title .. ": " .. tostring(val)
						end
						Callback(val)
					end
				end

				local optData = {
					name = Title,
					type = Selected and "priority_dropdown" or "dropdown",
					value = Default or (List and List[1]) or "",
					list = List,
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = dropdownFunction
				}
				Library.Options[Title] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[Title] = optData
				end

				table.insert(cache.listfunction[Section], {Name = Title, Element = DropdownFrame})
				return dropdownFunction

			end

			function sectionFunction.CreateBind(Setting, Callback)

				Setting = Setting or {}
				local TitleText = tostring(Setting.Title or Setting.Text or "")
				local currentKey = Setting.Default or Setting.Key or Enum.KeyCode.F
				local mode = Setting.Mode == "Hold" and "Hold" or "Toggle"
				local state, picking = false, false
				Callback = Callback or Setting.Callback or function() end
				local function keyName(key)
					return tostring(key):gsub("^Enum%.%w+%.", "")
				end

				local BindFrame = Instance.new("Frame")
				local BindCorner = Instance.new("UICorner")
				local BindBG = Instance.new("Frame")
				local ButtonCorner = Instance.new("UICorner")
				local BindButtonTitle = Instance.new("TextLabel")
				local Button = Instance.new("TextButton")
				local BindCor = Instance.new("Frame")
				local ButtonCorner_2 = Instance.new("UICorner")
				local Bindkey = Instance.new("TextButton")

				BindFrame.Name = TitleText.."bguvl"
				BindFrame.Parent = Section
				BindFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
				BindFrame.BackgroundTransparency = 1.000
				BindFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
				BindFrame.Size = UDim2.new(1, 0, 0, 35)

				BindCorner.CornerRadius = UDim.new(0, 4)
				BindCorner.Name = "BindCorner"
				BindCorner.Parent = BindFrame

				BindBG.Name = "Background1"
				BindBG.Parent = BindFrame
				BindBG.AnchorPoint = Vector2.new(0.5, 0.5)
				BindBG.Position = UDim2.new(0.5, 0, 0.5, 0)
				BindBG.Size = UDim2.new(1, -10, 1, 0)
				BindBG.BackgroundColor3 = cache.UIColor["Background 1 Color"]
				BindBG.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

				ButtonCorner.CornerRadius = UDim.new(0, 4)
				ButtonCorner.Name = "ButtonCorner"
				ButtonCorner.Parent = BindBG

				BindButtonTitle.Name = "TextColor"
				BindButtonTitle.Parent = BindBG
				BindButtonTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				BindButtonTitle.BackgroundTransparency = 1.000
				BindButtonTitle.Position = UDim2.new(0, 10, 0, 0)
				BindButtonTitle.Size = UDim2.new(1, -10, 1, 0)
				BindButtonTitle.Font = Enum.Font.GothamBlack
				BindButtonTitle.Text = TitleText
				BindButtonTitle.TextSize = 14.000
				BindButtonTitle.TextXAlignment = Enum.TextXAlignment.Left
				BindButtonTitle.TextColor3 = cache.UIColor["Text Color"]

				BindCor.Name = "Background2"
				BindCor.Parent = BindBG
				BindCor.AnchorPoint = Vector2.new(1, 0.5)
				BindCor.Position = UDim2.new(1, -5, 0.5, 0)
				BindCor.Size = UDim2.new(0, 150, 0, 25)
				BindCor.BackgroundColor3 = cache.UIColor["Background 2 Color"]

				ButtonCorner_2.CornerRadius = UDim.new(0, 4)
				ButtonCorner_2.Name = "ButtonCorner"
				ButtonCorner_2.Parent = BindCor

				Bindkey.Name = "Bindkey"
				Bindkey.Parent = BindCor
				Bindkey.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Bindkey.BackgroundTransparency = 1.000
				Bindkey.Size = UDim2.new(1, 0, 1, 0)
				Bindkey.Font = Enum.Font.GothamBold
				Bindkey.Text = keyName(currentKey)
				Bindkey.TextSize = 14.000
				Bindkey.TextColor3 = cache.UIColor["Text Color"]

				local binding = {}
				local optData = {name = TitleText, type = "keybind", value = currentKey,
					Page_Name = Page_Name, Section_Name = Section_Name, FunctionCreate = binding}
				function binding:Set(key)
					if key == nil then return end
					if mode == "Hold" and state then Callback(false, currentKey) end
					currentKey, state, picking = key, false, false
					optData.value, Bindkey.Text = key, keyName(key)
				end
				function binding:Get() return keyName(currentKey) end
				function binding:SetMode(value)
					if value ~= "Hold" and value ~= "Toggle" or value == mode then return end
					if mode == "Hold" and state then Callback(false, currentKey) end
					mode, state = value, false
				end
				function binding:GetMode() return mode end
				function binding:GetState() return state end
				local function inputKey(input)
					if input.KeyCode ~= Enum.KeyCode.Unknown then return input.KeyCode end
					local kind = input.UserInputType
					if kind == Enum.UserInputType.MouseButton1 or kind == Enum.UserInputType.MouseButton2
						or kind == Enum.UserInputType.MouseButton3 then return kind end
				end
				local function matches(key)
					if not key then return false end
					local aliases = {MouseLeft = "MouseButton1", MouseRight = "MouseButton2", MouseMiddle = "MouseButton3"}
					local expected = keyName(currentKey)
					return keyName(key) == (aliases[expected] or expected)
				end
				Bindkey.Activated:Connect(function()
					picking = true
					Bindkey.Text = "..."
				end)
				uis.InputBegan:Connect(function(input, processed)
					local key = inputKey(input)
					if picking then
						if key then binding:Set(key) end
						return
					end
					if processed or uis:GetFocusedTextBox() or not matches(key) or (mode == "Hold" and state) then return end
					state = not state
					Callback(state, key)
				end)
				uis.InputEnded:Connect(function(input)
					local key = inputKey(input)
					if mode == "Hold" and state and matches(key) then
						state = false
						Callback(false, key)
					end
				end)
				Library.Options[TitleText] = optData
				if type(getgenv().Options) == "table" then getgenv().Options[TitleText] = optData end
				table.insert(cache.listfunction[Section], {Name = TitleText, Element = BindFrame})
				return binding
			end

			function sectionFunction.CreateBox(Setting, Callback)

				local TitleText = tostring(Setting.Title) or ""
				local Placeholder = tostring(Setting.Placeholder) or ""
				local Default = Setting.Default or false
				local Number_Only = Setting.Number or false 
				local Callback = Callback or function() end

				local BoxFrame = Instance.new("Frame")
				local BoxCorner = Instance.new("UICorner")
				local BoxBG = Instance.new("Frame")
				local ButtonCorner = Instance.new("UICorner")
				local Boxtitle = Instance.new("TextLabel")
				local BoxCor = Instance.new("Frame")
				local ButtonCorner_2 = Instance.new("UICorner")
				local Boxxx = Instance.new("TextBox")
				local Lineeeee = Instance.new("Frame")
				local UICorner = Instance.new("UICorner")

				BoxFrame.Name = "BoxFrame"
				BoxFrame.Parent = Section
				BoxFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
				BoxFrame.BackgroundTransparency = 1.000
				BoxFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
				BoxFrame.Size = UDim2.new(1, 0, 0, 60)

				BoxCorner.CornerRadius = UDim.new(0, 4)
				BoxCorner.Name = "BoxCorner"
				BoxCorner.Parent = BoxFrame

				BoxBG.Name = "Background1"
				BoxBG.Parent = BoxFrame
				BoxBG.AnchorPoint = Vector2.new(0.5, 0.5)
				BoxBG.Position = UDim2.new(0.5, 0, 0.5, 0)
				BoxBG.Size = UDim2.new(1, -10, 1, 0)
				BoxBG.BackgroundColor3 = cache.UIColor["Background 1 Color"]
				BoxBG.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

				ButtonCorner.CornerRadius = UDim.new(0, 4)
				ButtonCorner.Name = "ButtonCorner"
				ButtonCorner.Parent = BoxBG

				Boxtitle.Name = "TextColor"
				Boxtitle.Parent = BoxBG
				Boxtitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Boxtitle.BackgroundTransparency = 1.000
				Boxtitle.Position = UDim2.new(0, 10, 0, 0)
				Boxtitle.Size = UDim2.new(1, -10, 0.5, 0)
				Boxtitle.Font = Enum.Font.GothamBlack
				Boxtitle.Text = TitleText
				Boxtitle.TextSize = 14.000
				Boxtitle.TextXAlignment = Enum.TextXAlignment.Left
				Boxtitle.TextColor3 = cache.UIColor["Text Color"]

				BoxCor.Name = "Background2"
				BoxCor.Parent = BoxBG
				BoxCor.AnchorPoint = Vector2.new(1, 0.5)
				BoxCor.ClipsDescendants = true
				BoxCor.Position = UDim2.new(1, -5, 0, 40)
				BoxCor.Size = UDim2.new(1, -10, 0, 25)
				BoxCor.BackgroundColor3 = Color3.fromRGB(38, 38, 46)

				ButtonCorner_2.CornerRadius = UDim.new(0, 4)
				ButtonCorner_2.Name = "ButtonCorner"
				ButtonCorner_2.Parent = BoxCor

				Boxxx.Name = "TextColorPlaceholder"
				Boxxx.Parent = BoxCor
				Boxxx.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Boxxx.BackgroundTransparency = 1.000
				Boxxx.Position = UDim2.new(0, 5, 0, 0)
				Boxxx.Size = UDim2.new(1, -5, 1, 0)
				Boxxx.Font = Enum.Font.GothamBold
				Boxxx.PlaceholderText = Placeholder
				Boxxx.Text = ""
				Boxxx.TextSize = 14.000
				Boxxx.TextXAlignment = Enum.TextXAlignment.Left
				Boxxx.PlaceholderColor3 = Color3.fromRGB(170, 170, 160)
				Boxxx.TextColor3 = Color3.fromRGB(235, 235, 230)

				Lineeeee.Name = "TextNSBoxLineeeee"
				Lineeeee.Parent = BoxCor
				Lineeeee.BackgroundTransparency = 1.000
				Lineeeee.Position = UDim2.new(0, 0, 1, -2)
				Lineeeee.Size = UDim2.new(1, 0, 0, 6)
				Lineeeee.BackgroundColor3 = cache.UIColor["Box Highlight Color"]


				UICorner.CornerRadius = UDim.new(1, 0)
				UICorner.Parent = Lineeeee

				Boxxx.Focused:Connect(function() 
					TweenService:Create(Lineeeee,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundTransparency = 0}):Play()
				end)

				if Number_Only then 
					Boxxx:GetPropertyChangedSignal("Text"):Connect(function()
						if tonumber(Boxxx.Text) then 
						else 
							Boxxx.PlaceholderText = Placeholder
							Boxxx.Text = ''
						end
					end)
				end

				Boxxx.FocusLost:Connect(function()
					TweenService:Create(Lineeeee,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundTransparency = 1}):Play()
					if Boxxx.Text ~= '' then
						Callback(Boxxx.Text)
					end
				end)

				local textbox_function = {}

				if Default then
					Boxxx.Text = Default
					Callback(Default)
				end

				function textbox_function.SetValue(Value)
					Boxxx.Text = Value
					Callback(Value)
				end 

				function textbox_function.GetValue()
					return Boxxx.Text
				end

				local optData = {
					name = TitleText,
					type = "box",
					value = Default or "",
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = textbox_function
				}
				Library.Options[TitleText] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[TitleText] = optData
				end

				table.insert(cache.listfunction[Section], {Name = TitleText, Element = BoxFrame})
				return textbox_function;


			end

			local function createSlider(Setting, Callback, parent)

				local TitleText = tostring(Setting.Title) or ""
				local minValue = tonumber(Setting.Min) or 0
				local maxValue = math.max(minValue, tonumber(Setting.Max) or 100)
				local Precise = Setting.Precise or false
				local DefaultValue = tonumber(Setting.Default) or 0

				local Callback = Callback or function() end


				local Callback = Callback or function() end

				local SliderFrame = Instance.new("Frame")
				local SliderCorner = Instance.new("UICorner")
				local SliderBG = Instance.new("Frame")
				local SliderBGCorner = Instance.new("UICorner")
				local SliderTitle = Instance.new("TextLabel")
				local SliderBar = Instance.new("Frame")
				local SliderButton = Instance.new("TextButton")
				local SliderBarCorner = Instance.new("UICorner")
				local Bar = Instance.new("Frame")
				local BarCorner = Instance.new("UICorner")
				local Sliderboxframe = Instance.new("Frame")
				local Sliderbox = Instance.new("UICorner")
				local Sliderbox_2 = Instance.new("TextBox")

				SliderFrame.Name = TitleText..'buda'
				SliderFrame.Parent = parent
				SliderFrame.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
				SliderFrame.BackgroundTransparency = 1.000
				SliderFrame.Position = UDim2.new(0, 0, 0.208333328, 0)
				SliderFrame.Size = UDim2.new(1, 0, 0, 50)

				SliderCorner.CornerRadius = UDim.new(0, 4)
				SliderCorner.Name = "SliderCorner"
				SliderCorner.Parent = SliderFrame

				SliderBG.Name = "Background1"
				SliderBG.Parent = SliderFrame
				SliderBG.AnchorPoint = Vector2.new(0.5, 0.5)
				SliderBG.Position = UDim2.new(0.5, 0, 0.5, 0)
				SliderBG.Size = UDim2.new(1, -10, 1, 0)
				SliderBG.BackgroundColor3 = cache.UIColor["Background 1 Color"]
				SliderBG.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]

				SliderBGCorner.CornerRadius = UDim.new(0, 4)
				SliderBGCorner.Name = "SliderBGCorner"
				SliderBGCorner.Parent = SliderBG

				SliderTitle.Name = "TextColor"
				SliderTitle.Parent = SliderBG
				SliderTitle.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				SliderTitle.BackgroundTransparency = 1.000
				SliderTitle.Position = UDim2.new(0, 10, 0, 0)
				SliderTitle.Size = UDim2.new(1, -10, 0, 25)
				SliderTitle.Font = Enum.Font.GothamBlack
				SliderTitle.Text = TitleText
				SliderTitle.TextSize = 14.000
				SliderTitle.RichText = true
				SliderTitle.TextXAlignment = Enum.TextXAlignment.Left
				SliderTitle.TextColor3 = cache.UIColor["Text Color"]

				SliderBar.Name = "SliderBar"
				SliderBar.Parent = SliderFrame
				SliderBar.AnchorPoint = Vector2.new(.5, 0.5)
				SliderBar.Position = UDim2.new(.5, 0, 0.5, 14)
				SliderBar.Size = UDim2.new(0, 400, 0, 6)
				SliderBar.BackgroundColor3 = cache.UIColor["Background 2 Color"]

				SliderButton.Name = "SliderButton "
				SliderButton.Parent = SliderBar
				SliderButton.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				SliderButton.BackgroundTransparency = 1.000
				SliderButton.Size = UDim2.new(1, 0, 1, 0)
				SliderButton.Font = Enum.Font.GothamBold
				SliderButton.Text = ""
				SliderButton.TextColor3 = Color3.fromRGB(230, 230, 230)
				SliderButton.TextSize = 14.000

				SliderBarCorner.CornerRadius = UDim.new(1, 0)
				SliderBarCorner.Name = "SliderBarCorner"
				SliderBarCorner.Parent = SliderBar

				Bar.Name = "Bar"
				Bar.BorderSizePixel = 0
				Bar.Parent = SliderBar
				Bar.Size = UDim2.new(0, 0, 1, 0)
				Bar.BackgroundColor3 = cache.UIColor["Slider Line Color"]

				BarCorner.CornerRadius = UDim.new(1, 0)
				BarCorner.Name = "BarCorner"
				BarCorner.Parent = Bar

				Sliderboxframe.Name = "Background2"
				Sliderboxframe.Parent = SliderFrame
				Sliderboxframe.AnchorPoint = Vector2.new(1, 0)
				Sliderboxframe.Position = UDim2.new(1, -10, 0, 5)
				Sliderboxframe.Size = UDim2.new(0, 150, 0, 25)
				Sliderboxframe.BackgroundColor3 = cache.UIColor["Background 2 Color"]

				Sliderbox.CornerRadius = UDim.new(0, 4)
				Sliderbox.Name = "Sliderbox"
				Sliderbox.Parent = Sliderboxframe

				Sliderbox_2.Name = "TextColor"
				Sliderbox_2.Parent = Sliderboxframe
				Sliderbox_2.BackgroundColor3 = Color3.fromRGB(230, 230, 230)
				Sliderbox_2.BackgroundTransparency = 1.000
				Sliderbox_2.Size = UDim2.new(1, 0, 1, 0)
				Sliderbox_2.Font = Enum.Font.GothamBold
				Sliderbox_2.Text = ""
				Sliderbox_2.TextSize = 14.000
				Sliderbox_2.TextColor3 = cache.UIColor["Text Color"]

				SliderButton.MouseEnter:Connect(function()
					TweenService:Create(Bar,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundColor3 = cache.UIColor["Slider Highlight Color"]}):Play()
				end)

				SliderButton.MouseLeave:Connect(function()
					TweenService:Create(Bar,TweenInfo.new(cache.UIColor["Tween Animation 2 Speed"]),{BackgroundColor3 = cache.UIColor["Slider Line Color"]}):Play()
				end)

				local currentValue = DefaultValue
				local callBackAndSetText = function(val)
					currentValue = val
					Sliderbox_2.Text = tostring(val)
					setSliderFill(Bar, val, minValue, maxValue)
					Callback(tonumber(val))
				end

				if DefaultValue then 
					if DefaultValue <= minValue then DefaultValue = minValue elseif DefaultValue >= maxValue then DefaultValue = maxValue end
					callBackAndSetText(DefaultValue)
				end

				local function GetSliderValue(value)
					local number = tonumber(value)
					if not number or number ~= number then
						Sliderbox_2.Text = tostring(currentValue)
						return
					end
					callBackAndSetText(math.clamp(number, minValue, maxValue))
				end
				bindSliderDrag(SliderFrame, SliderButton, SliderBar, minValue, maxValue, Precise, GetSliderValue)

				Sliderbox_2.FocusLost:Connect(function()
					GetSliderValue(Sliderbox_2.Text)
				end)


				local slider_function = {}

				function slider_function.SetValue(Value)
					GetSliderValue(Value)
				end

				function slider_function.GetValue()
					return tonumber(Sliderbox_2.Text) or DefaultValue
				end

				local optData = {
					name = TitleText,
					type = "slider",
					min = minValue,
					max = maxValue,
					step = Setting.Step or 1,
					value = DefaultValue,
					Page_Name = Page_Name,
					Section_Name = Section_Name,
					FunctionCreate = slider_function
				}
				Library.Options[TitleText] = optData
				if type(getgenv().Options) == "table" then
					getgenv().Options[TitleText] = optData
				end

				if parent == Section then table.insert(cache.listfunction[Section], {Name = TitleText, Element = SliderFrame}) end
				return slider_function


			end

			function sectionFunction.CreateSlider(Setting, Callback)
				return createSlider(Setting, Callback, Section)
			end

			function sectionFunction:AddDropdownSection(Setting)
				Setting = Setting or {}
				local title = tostring(Setting.Title or Setting.Text or "")
				local frame = Instance.new("Frame")
				frame.Name = "DropdownSection"
				frame.BackgroundColor3 = cache.UIColor["Background 1 Color"]
				frame.BackgroundTransparency = cache.UIColor["Background 1 Transparency"]
				frame.ClipsDescendants = true
				frame.Size = UDim2.new(1, -10, 0, 25)
				Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 4)

				local header = Instance.new("TextButton", frame)
				header.BackgroundTransparency = 1
				header.Size = UDim2.new(1, 0, 0, 25)
				header.Font = Enum.Font.GothamBlack
				header.TextSize = 14
				header.TextColor3 = cache.UIColor["Text Color"]
				header.TextXAlignment = Enum.TextXAlignment.Left
				header.Text = title
				local padding = Instance.new("UIPadding", header)
				padding.PaddingLeft = UDim.new(0, 10)
				padding.PaddingRight = UDim.new(0, 6)
				local arrow = Instance.new("ImageLabel", header)
				arrow.BackgroundTransparency = 1
				arrow.AnchorPoint = Vector2.new(1, 0.5)
				arrow.Position = UDim2.new(1, 0, 0.5, 0)
				arrow.Size = UDim2.fromOffset(15, 15)
				arrow.Image = "rbxassetid://6954383209"
				arrow.ImageColor3 = cache.UIColor["Dropdown Icon Color"]

				local list = Instance.new("ScrollingFrame", frame)
				list.BackgroundTransparency = 1
				list.BorderSizePixel = 0
				list.Position = UDim2.fromOffset(0, 25)
				list.Size = UDim2.new(1, 0, 1, -25)
				list.CanvasSize = UDim2.fromOffset(0, 0)
				list.AutomaticCanvasSize = Enum.AutomaticSize.Y
				list.ScrollingDirection = Enum.ScrollingDirection.Y
				list.ScrollBarThickness = 4
				local layout = Instance.new("UIListLayout", list)
				layout.SortOrder = Enum.SortOrder.LayoutOrder
				layout.Padding = UDim.new(0, 5)

				local group = {}
				local record = {Name = title, Element = frame, ChildNames = {}}
				local open = false
				local function updateHeight()
					local height = open and math.min(layout.AbsoluteContentSize.Y, 175) or 0
					frame.Size = UDim2.new(1, -10, 0, 25 + height)
				end
				function group:SetOpen(value)
					open = value == true
					list.Visible = open
					arrow.Rotation = open and 90 or 0
					updateHeight()
				end
				function group:GetOpen() return open end
				function group:SetTitle(value)
					local name = tostring(value or "")
					header.Text = name
					record.Name = name
				end
				function group:AddSlider(options, callback)
					local slider = table.clone(options or {})
					slider.Title = slider.Title or slider.Text or ""
					local control = createSlider(slider, callback or slider.Callback, list)
					table.insert(record.ChildNames, tostring(slider.Title))
					return control
				end
				header.Activated:Connect(function() group:SetOpen(not open) end)
				layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(updateHeight)
				group:SetOpen(Setting.DefaultOpen)
				frame.Parent = Section
				table.insert(cache.listfunction[Section], record)
				return group
			end

			return sectionFunction

		end

		return pageFunction

	end
	SearchBox:GetPropertyChangedSignal("Text"):Connect(function()
		local query = SearchBox.Text:lower()
		local matches = {}
		local firstPage
		for section, tab in pairs(cache.listtab) do
			local sectionMatch = tab.Name:lower():find(query, 1, true) ~= nil
			local anyMatch = sectionMatch
			for _, control in ipairs(cache.listfunction[section]) do
				local controlMatch = control.Name:lower():find(query, 1, true) ~= nil
				if not controlMatch and control.ChildNames then
					for _, name in ipairs(control.ChildNames) do
						if name:lower():find(query, 1, true) then
							controlMatch = true
							break
						end
					end
				end
				control.Element.Visible = sectionMatch or controlMatch
				anyMatch = anyMatch or controlMatch
			end
			tab.MainMatch = anyMatch
			section.Visible = anyMatch and (query ~= "" or tab.Name:lower():find(tab.SectionQuery or "", 1, true) ~= nil)
			if section.Visible then
				matches[tab[1]] = true
				matches[tab[2]] = true
				if not firstPage or tab[2].LayoutOrder < firstPage.LayoutOrder then firstPage = tab[2] end
			end
		end
		for _, tabButton in ipairs(ControlList:GetChildren()) do
			if tabButton:IsA("GuiObject") then tabButton.Visible = query == "" or matches[tabButton] == true end
		end
		for _, page in ipairs(MainPage:GetChildren()) do
			if page:IsA("GuiObject") then page.Visible = query == "" or matches[page] == true end
		end
		if query ~= "" and firstPage and not matches[UIPage.CurrentPage] then selectPage(firstPage, false) end
	end)
	return Main_Function
end

Library.CreateNoti({Title = 'Notification', Desc = 'The UI starts hidden.\nPress Left Ctrl, Right Ctrl, or tap the logo at the bottom-left to toggle the GUI.', ShowTime = 10}, true)

return Library
