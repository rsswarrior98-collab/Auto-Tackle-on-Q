# Auto-Tackle-on-Q
Helps you automatically tackle people after they use q


--// Auto-tackle on enemy dribble animations (toggle with F)
--// LocalScript (StarterPlayerScripts recommended)

local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Debris = game:GetService("Debris")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local localPlayer = Players.LocalPlayer

--========================================================
-- GUI (visible toggle)
--========================================================
local function makeGui()
	local playerGui = localPlayer:WaitForChild("PlayerGui")

	local gui = playerGui:FindFirstChild("AutoTackleGui")
	if gui then return gui end

	gui = Instance.new("ScreenGui")
	gui.Name = "AutoTackleGui"
	gui.ResetOnSpawn = false
	gui.Parent = playerGui

	local label = Instance.new("TextLabel")
	label.Name = "Status"
	label.Position = UDim2.new(0, 12, 0, 12)
	label.Size = UDim2.new(0, 260, 0, 34)
	label.BackgroundTransparency = 0.25
	label.BorderSizePixel = 0
	label.Font = Enum.Font.GothamBold
	label.TextSize = 16
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.Text = "Auto Tackle: OFF  (F)"
	label.TextColor3 = Color3.fromRGB(255, 90, 90)
	label.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
	label.Parent = gui

	local pad = Instance.new("UIPadding")
	pad.PaddingLeft = UDim.new(0, 10)
	pad.Parent = label

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 10)
	corner.Parent = label

	return gui
end

local gui = makeGui()
local statusLabel = gui:WaitForChild("Status")

local enabled = false
local function setEnabled(v)
	enabled = v
	if enabled then
		statusLabel.Text = "Auto Tackle: ON   (F)"
		statusLabel.TextColor3 = Color3.fromRGB(90, 255, 120)
	else
		statusLabel.Text = "Auto Tackle: OFF  (F)"
		statusLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
	end
end
setEnabled(false)

--========================================================
-- Build “allowed dribble animation ids” set
--========================================================
local animIds = {}
local function addAnim(animObj)
	if typeof(animObj) == "Instance" and animObj:IsA("Animation") then
		local id = animObj.AnimationId
		if id and id ~= "" then
			animIds[id] = true
		end
	end
end

local Animations = ReplicatedStorage:WaitForChild("Animations")
local Dribble = Animations:WaitForChild("Dribble")

addAnim(Dribble:WaitForChild("Antony Spin"))
addAnim(Dribble:WaitForChild("Ball Hop"))
addAnim(Dribble:WaitForChild("Cruyff Turn"))
addAnim(Dribble:WaitForChild("Drag Back"))
addAnim(Dribble:WaitForChild("Elastico"))
addAnim(Dribble:WaitForChild("Jump Deke"))
addAnim(Dribble:WaitForChild("La Croqueta1"))
addAnim(Dribble:WaitForChild("La Croqueta2"))
addAnim(Dribble:WaitForChild("Rainbow Flick"))
addAnim(Dribble:WaitForChild("Ronaldo Chop"))
addAnim(Dribble:WaitForChild("Sombrero Flick"))
addAnim(Dribble:WaitForChild("Spin"))
addAnim(Dribble:WaitForChild("StepOver"))
addAnim(Dribble:WaitForChild("Twist Flip"))

local function isTrackedDribble(track)
	local anim = track and track.Animation
	return anim and animIds[anim.AnimationId] == true
end

--========================================================
-- Local character refs
--========================================================
local character, humanoidRootPart, humanoid

local function onLocalCharacter(char)
	character = char
	humanoidRootPart = char:WaitForChild("HumanoidRootPart")
	humanoid = char:WaitForChild("Humanoid")
end

localPlayer.CharacterAdded:Connect(onLocalCharacter)
if localPlayer.Character then
	onLocalCharacter(localPlayer.Character)
end

--========================================================
-- Helpers
--========================================================
local function isEnemy(plr)
	if plr == localPlayer then return false end
	if localPlayer.Team ~= nil and plr.Team ~= nil then
		return plr.Team ~= localPlayer.Team
	end
	return true -- if teams aren't set, treat as enemy
end

local function isGrounded()
	if not humanoid then return false end
	if humanoid.FloorMaterial == Enum.Material.Air then return false end
	local st = humanoid:GetState()
	if st == Enum.HumanoidStateType.Freefall or st == Enum.HumanoidStateType.Jumping then
		return false
	end
	return true
end

local function getBall()
	return workspace:FindFirstChild("ball")
end

-- slightly better prediction: uses velocity + lead time based on distance
local function predictedBallPos(ball, fromPos)
	local v = ball.AssemblyLinearVelocity or ball.Velocity
	local dist = (ball.Position - fromPos).Magnitude

	-- lead time scales a bit with distance (clamped)
	local lead = math.clamp(0.10 + (dist / 120) * 0.08, 0.10, 0.22)
	return ball.Position + v * lead
end

--========================================================
-- Tackle logic
--========================================================
local canTackle = true
local scheduledGlobal = false

local function startTackleSequence()
	if not enabled then return end
	if not canTackle then return end
	if not humanoidRootPart or not humanoid or not character or not character.Parent then return end
	if not isGrounded() then return end

	local ball = getBall()
	if not ball then return end

	canTackle = false

	-- clean up any leftovers so movement/aim doesn't stack
	local oldVel = humanoidRootPart:FindFirstChild("AutoTackleVelocity")
	if oldVel then oldVel:Destroy() end
	local oldGyro = humanoidRootPart:FindFirstChild("AutoTackleGyro")
	if oldGyro then oldGyro:Destroy() end

	local startTime = tick()
	local launched = false

	-- Rotation lock starts now, but MUST stop once movement launches (requirement #2)
	local rotConn
	rotConn = RunService.Heartbeat:Connect(function()
		if launched then
			rotConn:Disconnect()
			return
		end
		if not humanoidRootPart or not humanoidRootPart.Parent then
			rotConn:Disconnect()
			return
		end
		if tick() - startTime > 0.25 then
			rotConn:Disconnect()
			return
		end
		if ball and ball.Parent then
			local p = predictedBallPos(ball, humanoidRootPart.Position)
			humanoidRootPart.CFrame = CFrame.new(
				humanoidRootPart.Position,
				Vector3.new(p.X, humanoidRootPart.Position.Y, p.Z)
			)
		end
	end)

	-- Fire tackle + push shortly after lock begins
	task.delay(0.01, function()
		if not enabled then return end
		if not humanoidRootPart or not humanoidRootPart.Parent then return end
		if not isGrounded() then return end
		if not ball or not ball.Parent then return end

		-- compute direction using predicted position at the actual launch moment
		local p = predictedBallPos(ball, humanoidRootPart.Position)
		local lookAtCFrame = CFrame.new(
			humanoidRootPart.Position,
			Vector3.new(p.X, humanoidRootPart.Position.Y, p.Z)
		)

		ReplicatedStorage.Remotes.Action:FireServer("Tackle")

		local tackleDirection = lookAtCFrame.LookVector.Unit
		local velocity = tackleDirection * 50

		launched = true -- stops the rotation lock immediately (requirement #2)

		local bodyVelocity = Instance.new("BodyVelocity")
		bodyVelocity.Name = "AutoTackleVelocity"
		bodyVelocity.Velocity = velocity
		bodyVelocity.MaxForce = Vector3.new(50000000, 0, 50000000)
		bodyVelocity.Parent = humanoidRootPart
		Debris:AddItem(bodyVelocity, 0.65)

		local bodyGyro = Instance.new("BodyGyro")
		bodyGyro.Name = "AutoTackleGyro"
		bodyGyro.P = 950000
		bodyGyro.MaxTorque = Vector3.new(0, 100000, 0)
		bodyGyro.CFrame = lookAtCFrame
		bodyGyro.Parent = humanoidRootPart
		Debris:AddItem(bodyGyro, 0.65)
	end)

	task.delay(2, function()
		canTackle = true
	end)
end

--========================================================
-- Listen for enemy dribble animations
-- Requirement #1: delay depends on distance (<=10 studs => 0.375, else 0.275)
-- Requirement #4: improved prediction is inside tackle sequence
--========================================================
local animConnections = {} -- [Player] = RBXScriptConnection

local function hookPlayer(plr)
	if plr == localPlayer then return end

	local function hookCharacter(char)
		if animConnections[plr] then
			animConnections[plr]:Disconnect()
			animConnections[plr] = nil
		end

		local hum = char:WaitForChild("Humanoid", 10)
		local enemyHRP = char:WaitForChild("HumanoidRootPart", 10)
		if not hum or not enemyHRP then return end

		animConnections[plr] = hum.AnimationPlayed:Connect(function(track)
			if not enabled then return end
			if not canTackle then return end
			if not isEnemy(plr) then return end
			if not isTrackedDribble(track) then return end
			if scheduledGlobal then return end
			if not humanoidRootPart or not humanoidRootPart.Parent then return end
			if not isGrounded() then return end

			-- distance check at the moment the animation begins
			local dist = (enemyHRP.Position - humanoidRootPart.Position).Magnitude
			local preTackleDelay = (dist <= 10) and 0.375 or 0.275

			-- start sequence slightly earlier so the actual "Tackle" fire is ~exactly at preTackleDelay
			local startDelay = math.max(0, preTackleDelay - 0.01)

			scheduledGlobal = true
			task.delay(startDelay, function()
				scheduledGlobal = false

				-- re-check at execution time
				if not enabled then return end
				if not canTackle then return end
				if not isEnemy(plr) then return end
				if not isGrounded() then return end
				if track and track.IsPlaying == false then return end

				startTackleSequence()
			end)
		end)
	end

	plr.CharacterAdded:Connect(hookCharacter)
	if plr.Character then
		hookCharacter(plr.Character)
	end
end

for _, plr in ipairs(Players:GetPlayers()) do
	hookPlayer(plr)
end

Players.PlayerAdded:Connect(hookPlayer)
Players.PlayerRemoving:Connect(function(plr)
	if animConnections[plr] then
		animConnections[plr]:Disconnect()
		animConnections[plr] = nil
	end
end)

--========================================================
-- Toggle key (F)
--========================================================
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.F then
		setEnabled(not enabled)
	end
end)
