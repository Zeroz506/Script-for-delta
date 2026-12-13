-- prometheus: 1635 string-table lookups replaced by the values the script decoded at run time
-- prometheus: control-flow flattening undone: 880 blocks of one dispatcher loop back to 131 function(s)
-- prometheus: scaffolding nothing refers to any more removed (4 statement(s): string table `q` (1133 strings) with its decoder and accessor)
-- prometheus: WrapInFunction wrapper removed
-- prometheus: AntiTamper self-check removed (30 statements; it compares error line numbers, so it fails on any reformatted copy)
-- prometheus: EncryptStrings: 865 encrypted strings replaced by what the script's own decryptor returns (run in the sandbox)
-- prometheus: scaffolding nothing refers to any more removed (21 statement(s): local `v60`, local `v61`, local `v62`, ...)
-- prometheus: this Vmify passes value lists through tables, which drops trailing nils (`print("a", f())` prints only "a" when f returns nil); the lifted code keeps that with `trim_nils`
-- prometheus: 8 run(s) of statements put in `do ... end` blocks: Luau allows only 200 locals in scope in one function
local function trim_nils(...)
	return table.unpack({ ... })
end
if getgenv().Tawxm_Loaded then
	pcall(function()
		if getgenv().Tawxm_Unload then
			getgenv().Tawxm_Unload()
		end
	end)
end
getgenv().Tawxm_Loaded = true
local function v99()
	local v100 = getrawmetatable(game)
	if setreadonly then
		setreadonly(v100, false)
	end
	local v101 = v100.__namecall
	v100.__namecall = newcclosure(function(a3, ...)
		local v102 = a3
		local v103 = getnamecallmethod()
		local v106 = v103
		local v107 = v103 == "Kick"
		local v108 = v107
		if not v107 then
			v108 = v106 == "kick"
		end
		local v109 = v108
		if v108 then
			v109 = not checkcaller()
		end
		if v109 then
			return nil
		end
		local v110 = v106 == "FireServer"
		local v111 = v110
		local v112 = v110
		if not v111 then
			v112 = v106 == "InvokeServer"
		end
		local v113 = v112
		if v112 then
			v113 = not checkcaller()
		end
		if v113 then
			local v114 = tostring(v102)
			local v115 = v114:lower()
			local v116 = v115
			local v119 = v115:find("ban")
			local v120 = v119
			local v121 = v119
			if not v120 then
				local v124 = v116:find("cheat")
				local v125 = v124
				local v126 = v124
				if not v125 then
					local v127 = "detect"
					local v128 = v116:find(v127)
					local v129 = v128
					local v130 = v128
					if not v129 then
						local v131 = v116:find("flag")
						local v132 = v131
						if not v131 then
							local v133 = "report"
							local v134 = v116:find(v133)
							local v135 = v134
							local v136 = v134
							if not v135 then
								v136 = v116:find("log")
							end
							v132 = v136
						end
						v130 = v132
					end
					v126 = v130
				end
				v121 = v126
			end
			if v121 then
				return nil
			end
		end
		return v101(v102, trim_nils(...))
	end)
	if setreadonly then
		setreadonly(v100, true)
	end
end
local v137 = {}
local v138 = nil
pcall(v99)
local function v139()
	if v138 then
		pcall(function()
			local v140 = v138
			v140:Destroy()
		end)
		v138 = nil
	end
end
getgenv().Tawxm_Unload = function()
	local v141, v142, v143 = pairs(v137)
	for v144, v145 in v141, v142, v143 do
		local v146 = v145
		pcall(function()
			local v147 = v146
			v147:Disconnect()
		end)
	end
	v139()
	getgenv().Tawxm_Loaded = false
end
local v148 = loadstring
local v149 = game
local v150 = "https://sirius.menu/gen2"
local v151 = v148(trim_nils(v149:HttpGet(v150)))()
local v152 = { name = "lunaris script", subtitle = "By vyral" }
local v153 = v151:CreateWindow(v152)
local v154 = v153
local v155 = "name"
local v156 = "Information"
local v157 = v154:CreateTab({ [v155] = v156, icon = 134672809813250 })
local v158 = v153
local v159 = "name"
local v160 = "Teams"
local v163 = v158:CreateTab({ [v159] = v160, icon = 15192363772 })
local v164 = v153
local v165 = "name"
local v166 = "Gamepass"
local v169 = v164:CreateTab({ [v165] = v166, icon = 11385419674 })
local v170 = v153
local v171 = "name"
local v172 = "GK"
local v173 = v170:CreateTab({ [v171] = v172, icon = 13124276806 })
local v174 = v153
local v175 = "name"
local v176 = "Player"
local v177 = v174:CreateTab({ [v175] = v176, icon = 18785265681 })
local v178 = v153
local v179 = v178:CreateTab({ name = "Settings", icon = 9405931578 })
do
	local v180 = {
		name = "Copy Link Discord",
		callback = function()
			if setclipboard then
				setclipboard("https://discord.gg/bjYSxQCP9g")
				local v181 = v153
				local v182 = { title = "Discord Link", content = "Copied link to clipboard!", duration = 3 }
				v181:Notify(v182)
			elseif toclipboard then
				toclipboard("https://discord.gg/bjYSxQCP9g")
				local v183 = v153
				v183:Notify({ title = "Discord Link", content = "Copied link to clipboard!", duration = 3 })
			else
				local v186 = v153
				local v187 = "title"
				local v188 = "Error"
				local v189 = "content"
				v186:Notify({
					[v187] = v188,
					[v189] = "Your executor does not support clipboard functions.",
					duration = 3,
				})
			end
		end,
	}
	v157:CreateButton(v180)
end
local v190 = game
local v191 = v190:GetService("Players").LocalPlayer
local v192 = game
local v193 = "RunService"
local v194 = v192:GetService(v193)
local v195 = game
local v196 = "TeleportService"
local v197 = v195:GetService(v196)
local v198 = game
local v201 = v198:GetService("HttpService")
local v202 = game
local v203 = v202:GetService("ReplicatedStorage")
local v204 = game
local v205 = "VirtualUser"
local v206 = v204:GetService(v205)
local v207 = game
local v208 = v207:GetService("VirtualInputManager")
local v209 = game
local v210 = v209:GetService("UserInputService")
local v211 = "Remotes"
local v212 = v203:WaitForChild(v211)
local v213 = v212
local v216 = v213:WaitForChild("Action")
local v217 = v212
local v218 = "TeamChange"
local v219 = v217:WaitForChild(v218)
local v220 = v212
local v221 = v220:WaitForChild("Jersey")
local function v222()
	local v223 = v212
	local v224 = "ShootTheBaII"
	local v225 = v223:FindFirstChild(v224)
	local v226 = v225
	local v227 = v225
	if not v226 then
		local v228 = v212
		v227 = v228:FindFirstChild("ShootTheBall")
	end
	return v227
end
do
	local v229 = "name"
	local v230 = "Unlock All Gamepass"
	local v231 = "callback"
	v169:CreateButton({
		[v229] = v230,
		[v231] = function()
			local v232 = { 252525459, 252525830, 252525072, 255752745 }
			local v233 = game
			local v234 = v233:GetService("MarketplaceService")
			pcall(function()
				local v235 = hookfunction
				local v236 = v235
				local v237 = v235
				if v236 then
					v237 = v234
				end
				if v237 then
					local v238 = nil
					v238 = hookfunction(v234.UserOwnsGamePassAsync, function(a4, a5, a6)
						local v239 = a5
						local v240 = a4
						local v241 = a6
						if table.find(v232, a6) then
							return true
						end
						return v238(v240, v239, v241)
					end)
				end
			end)
			pcall(function()
				local v242 = nil
				v242 = hookmetamethod(game, "__namecall", function(a7, ...)
					local v243 = a7
					local v244 = getnamecallmethod()
					local v245 = not checkcaller()
					local v246 = { ... }
					local v247 = v245
					local v248 = v246
					if v245 then
						local v249 = v244 == "UserOwnsGamePassAsync"
						local v250 = v249
						if not v249 then
							v250 = v244 == "userOwnsGamePassAsync"
						end
						v247 = v250
					end
					if v247 and table.find(v232, v248[2]) then
						return true
					end
					return v242(v243, trim_nils(...))
				end)
			end)
			local v251 = v153
			local v252 = "title"
			local v253 = "Gamepass"
			local v254 = "content"
			local v255 = "Unlocked all requested gamepasses!"
			local v256 = "duration"
			v251:Notify({ [v252] = v253, [v254] = v255, [v256] = 3 })
		end,
	})
	local v257 = "Ronaldooooo"
	local v258 = 7
	local v259 = "name"
	local v260 = "Name"
	local v261 = "placeholdertext"
	v169:CreateInput({
		[v259] = v260,
		[v261] = "Ronaldooooo",
		removetextafterfocuslost = false,
		callback = function(a8)
			v257 = a8
		end,
	})
	local v262 = "name"
	local v263 = "Number"
	local v264 = "placeholdertext"
	local v265 = "7"
	local v266 = "removetextafterfocuslost"
	v169:CreateInput({
		[v262] = v263,
		[v264] = v265,
		[v266] = false,
		callback = function(a9)
			v258 = tonumber(a9) or 7
		end,
	})
	v169:CreateButton({
		name = "Apply Jersey",
		callback = function()
			pcall(function()
				local v267 = v221
				v267:FireServer(v257, tonumber(v258) or 7)
				local v268 = v153
				local v269 = "title"
				local v270 = "Jersey Updated"
				local v271 = "content"
				local v272 = "Applied Name: " .. tostring(v257) .. " | Number: " .. tostring(v258)
				local v273 = "duration"
				v268:Notify({ [v269] = v270, [v271] = v272, [v273] = 3 })
			end)
		end,
	})
end
local v274 = false
local v275 = false
local v276 = false
local v277 = nil
local v278 = false
local v279 = false
local v280 = 10
local v281 = false
local v282 = false
local v283 = 35
local v284 = false
local v285 = nil
local v286 = false
local v287 = 12
local v288 = false
local v289 = false
local v290 = false
local v291 = false
local v292 = false
local v293 = false
local v294 = false
local v295 = false
local v296 = nil
local v297 = false
local v298 = false
local v299 = false
local v300 = 0
local v301 = false
local v302 = false
local v303 = false
local v304 = false
local v305 = false
do
	local v306 = "name"
	local v307 = "Auto Join Player Away"
	local v308 = "flag"
	v163:CreateToggle({
		[v306] = v307,
		[v308] = "AutoPlayerAway",
		callback = function(a10)
			v290 = a10
		end,
	})
end
local v311 = "name"
local v312 = "Auto Join GK Away"
local v313 = "flag"
local function v314(a11, a12)
	local v315 = not a11
	local v316 = a12
	if v315 then
		return
	end
	local v317 = v316:FindFirstChildOfClass("Humanoid")
	local v318 = "Animations"
	local v319 = v316:FindFirstChild(v318)
	local v320 = v317
	local v321 = v320
	if v320 then
		local v322 = v319
		local v323 = v322
		local v324 = v322
		if v323 then
			local v325 = v319
			v324 = v325:FindFirstChild("RShoot")
		end
		v321 = v324
	end
	if v321 then
		pcall(function()
			local v326 = v317
			local v327 = v319
			local v328 = "RShoot"
			local v329 = v326:LoadAnimation(v327[v328])
			v329.Priority = Enum.AnimationPriority.Action4
			v329:Play()
		end)
	end
	task.wait(0.08)
	local v330 = v222()
	if v330 then
		if math.random(1, 2) == 1 then
			pcall(function()
				local v331 = v330
				local v332 = Vector3.new(0.94845896959305, 0.22069707512856, 0.22741715610027)
				local v333 = CFrame.new(21.878276824951, 1.4615201950073, -29.215856552124, -0.23488938808441, -0.00000076644482760457, -0.97202229499817, -0.0000048664614951122, 1, 0.00000038747543840145, 0.97202229499817, 0.0000048213223635685, -0.23488938808441)
				local v334 = Vector3.new(1896.91796875, 441.39416503906, 454.83432006836)
				local v335 = "Left"
				local v336 = "Left"
				v331:FireServer(v332, v333, 0.99036836624146, v334, false, true, v335, true, false, v336)
			end)
		else
			pcall(function()
				local v337 = v330
				local v338 = Vector3.new(-0.99164444208145, 0.12890838086605, -0.0048946919851005)
				local v339 = CFrame.new(20.02117729187, 1.4615142345428, 2.6122756004333, 0.015038192272186, 0.00000042712417780422, 0.99988692998886, -0.00003222597297281, 1, 0.000000057505531003699, -0.99988692998886, -0.000032223193557002, 0.015038192272186)
				local v340 = "new"
				v337:FireServer(v338, v339, 1.2975659370422, Vector3[v340](-1983.2889404297, 257.81677246094, -9.7893838882446), false, true, "Right", true, false, "Right")
			end)
		end
	end
end
local function v341(a13, a14)
	local v342 = a13
	local v343 = a14
	if not v342 then
		return
	end
	local v344 = "Humanoid"
	local v345 = v343:FindFirstChildOfClass(v344)
	local v346 = v343:FindFirstChild("Animations")
	local v347 = v345
	local v348 = v347
	if v347 then
		local v349 = v346
		local v350 = v349
		local v351 = v349
		if v350 then
			local v352 = v346
			local v353 = "RShoot"
			v351 = v352:FindFirstChild(v353)
		end
		v348 = v351
	end
	if v348 then
		pcall(function()
			local v354 = v345
			local v355 = v346.RShoot
			local v356 = v354:LoadAnimation(v355)
			v356.Priority = Enum.AnimationPriority.Action4
			v356:Play()
		end)
	end
	task.wait(0.08)
	local v357
	if v191.TeamColor == BrickColor.new(23) then
		local v358 = workspace
		v357 = v358:FindFirstChild("HomeGoal")
	elseif v191.TeamColor == BrickColor.new(141) then
		local v361 = workspace
		v357 = v361:FindFirstChild("AwayGoal")
	else
		local v362 = workspace
		local v365 = v362:FindFirstChild("HomeGoal")
		local v366 = v365
		if not v365 then
			local v367 = workspace
			v366 = v367:FindFirstChild("AwayGoal")
		end
		v357 = v366
	end
	local v370 = v357
	local v371 = v357
	if v370 then
		local v372 = "Targets"
		v371 = v357:FindFirstChild(v372)
	end
	if v371 then
		local v373 = v357.Targets
		local v374 = v373:GetChildren()
		if #v374 > 0 then
			local v375 = (v374[math.random(1, #v374)].Position - v342.Position).Unit
			local v376 = v375 * 2000
			local v377 = v222()
			if v377 then
				pcall(function()
					local v378 = v377
					local v379 = v375
					local v380 = v342.CFrame
					local v381 = v376
					local v382 = "None"
					v378:FireServer(v379, v380, 1.24, v381, false, true, v382, true, false, "Right")
				end)
			end
		end
	end
end
do
	v163:CreateToggle({
		[v311] = v312,
		[v313] = "AutoGKAway",
		callback = function(a15)
			v291 = a15
		end,
	})
	local v383 = "name"
	local v384 = "Auto Join Player Home"
	local v385 = "flag"
	local v386 = "AutoPlayerHome"
	v163:CreateToggle({
		[v383] = v384,
		[v385] = v386,
		callback = function(a16)
			v292 = a16
		end,
	})
	v163:CreateToggle({
		name = "Auto Join GK Home",
		flag = "AutoGKHome",
		callback = function(a17)
			v293 = a17
		end,
	})
end
local v387 = "name"
local function v388(a18)
	local v389 = a18
	pcall(function()
		local v390 = v208
		v390:SendKeyEvent(true, v389, false, game)
		task.wait(0.05)
		local v391 = v208
		v391:SendKeyEvent(false, v389, false, game)
	end)
end
do
	local v392 = "Join Player Away"
	v163:CreateButton({
		[v387] = v392,
		callback = function()
			pcall(function()
				local v393 = v219
				local v394 = BrickColor.new
				v393:FireServer(v394("Bright blue"), "Player")
			end)
		end,
	})
	local v397 = "name"
	v163:CreateButton({
		[v397] = "Join GK Away",
		callback = function()
			pcall(function()
				local v400 = v219
				local v401 = BrickColor.new("Bright blue")
				v400:FireServer(v401, "Goalie")
			end)
		end,
	})
	local v402 = "name"
	local v403 = "Join Player Home"
	v163:CreateButton({
		[v402] = v403,
		callback = function()
			pcall(function()
				local v404 = v219
				local v405 = BrickColor.new
				v404:FireServer(v405("Earth green"), "Player")
			end)
		end,
	})
	local v406 = "name"
	local v407 = "Join GK Home"
	v163:CreateButton({
		[v406] = v407,
		callback = function()
			pcall(function()
				local v408 = v219
				local v409 = BrickColor.new
				local v410 = "Earth green"
				v408:FireServer(v409(v410), "Goalie")
			end)
		end,
	})
	pcall(function()
		if v191 then
			hookfunction(v191.Kick, function() end)
		end
	end)
end
local v411 = nil
local function v412()
	local v413 = pairs
	local v414 = workspace
	local v415, v416, v417 = v413(v414:GetChildren())
	for v418, v419 in v415, v416, v417 do
		local v420 = v419:IsA("BasePart")
		local v421 = v420
		local v422 = v420
		if v421 then
			local v423 = v419.Name
			local v424 = v423:lower() == "ball"
			local v425 = v424
			if v424 then
				v425 = v419:FindFirstChild("BallValue")
			end
			v422 = v425
		end
		if v422 then
			return v419
		end
	end
	local v426 = pairs
	local v427 = workspace
	local v428, v429, v430 = v426(unpack({ v427:GetDescendants() }))
	for v431, v432 in v428, v429, v430 do
		local v433 = v432:IsA("BasePart")
		local v434 = v433
		if v433 then
			local v435 = v432.Name
			local v436 = v435:lower() == "ball"
			local v437 = v436
			if v436 then
				v437 = v432:FindFirstChild("BallValue")
			end
			v434 = v437
		end
		if v434 then
			return v432
		end
	end
	return nil
end
local function v440(a19)
	local v441 = a19
	if not a19 then
		return nil
	end
	if not v441:IsA("Model") then
		if v441:IsA("BasePart") then
			return v441.Position
		end
		return nil
	end
	if v441.PrimaryPart then
		return v441.PrimaryPart.Position
	end
	local v444 = v441:FindFirstChildWhichIsA("BasePart", true)
	local v445 = v444
	if v444 then
		return v445.Position
	end
	return v441:GetPivot().Position
end
local function v446(a20)
	local v447 = a20
	local v448 = v191.Character
	local v449 = v448
	local v450 = not v448
	local v451 = v450
	if not v450 then
		local v452 = "HumanoidRootPart"
		v451 = not v449:FindFirstChild(v452)
	end
	if v451 then
		return false
	end
	local v453 = v449.HumanoidRootPart
	local v454 = pairs
	local v455 = game
	local v456 = "Players"
	local v457 = v455:GetService(v456)
	local v458, v459, v460 = v454(trim_nils(v457:GetPlayers()))
	for v461, v462 in v458, v459, v460 do
		local v463 = v411(v462)
		local v464 = v463
		if v463 then
			local v465 = v462.Character
			local v466 = v465
			if v465 then
				local v467 = v462.Character
				local v468 = "HumanoidRootPart"
				v466 = v467:FindFirstChild(v468)
			end
			v464 = v466
		end
		if v464 then
			local v469 = v462.Character
			local v470 = v469
			local v471 = v469.HumanoidRootPart
			local v473 = v471
			if (v471.Position - v453.Position).Magnitude <= v447 then
				local v474 = v473.AssemblyLinearVelocity
				local v475 = v474
				if v474.Magnitude > 18 then
					local v476 = (v453.Position - v473.Position).Unit
					local v477 = v475.Unit
					if v477:Dot(v476) > 0.3 then
						return true
					end
				end
				local v478 = { pairs(trim_nils(v470:GetAttributes())) }
				for v479, v480 in v478[1], v478[2], v478[3] do
					local v481 = tostring(v479)
					local v482 = v481:lower()
					local v485 = v482
					local v486 = v482:find("tackle")
					local v487 = v486
					if not v486 then
						local v490 = v485:find("slide")
						local v491 = v490
						if not v490 then
							local v492 = "steal"
							local v493 = v485:find(v492)
							local v494 = v493
							local v495 = v493
							if not v494 then
								v495 = v485:find("action")
							end
							v491 = v495
						end
						v487 = v491
					end
					if v487 then
						local v496 = v480 == true
						local v497 = v496
						local v498 = v496
						if not v497 then
							local v499 = tostring(v480)
							local v500 = v499:lower()
							local v503 = v500:find("tackle")
							local v504 = v503
							local v505 = v503
							if not v504 then
								local v506 = tostring(v480)
								local v507 = v506:lower()
								local v508 = "slide"
								v505 = v507:find(v508)
							end
							v498 = v505
						end
						if v498 then
							return true
						end
					end
				end
				local v509 = { pairs(v470:GetChildren()) }
				for v510, v511 in v509[1], v509[2], v509[3] do
					local v512 = v511:IsA("BoolValue")
					local v513 = v512
					if v512 then
						v513 = v511.Value == true
					end
					if v513 then
						local v514 = v511.Name
						local v515 = v514:lower()
						local v516 = v515:find("tackle")
						local v517 = v516
						if not v516 then
							local v518 = v515:find("slide")
							local v519 = v518
							if not v518 then
								local v520 = v515:find("steal")
								local v521 = v520
								if not v520 then
									local v522 = "tackling"
									local v523 = v515:find(v522)
									local v524 = v523
									if not v523 then
										local v525 = v515:find("trip")
										local v526 = v525
										local v527 = v525
										if not v526 then
											local v528 = "dive"
											v527 = v515:find(v528)
										end
										v524 = v527
									end
									v521 = v524
								end
								v519 = v521
							end
							v517 = v519
						end
						if v517 then
							return true
						end
					else
						local v529 = v511.Name == "Bools"
						local v530 = v529
						local v531 = v529
						if not v530 then
							v531 = v511.Name == "Status"
						end
						if v531 then
							local v532 = { pairs(v511:GetChildren()) }
							for v533, v534 in v532[1], v532[2], v532[3] do
								local v537 = v534:IsA("BoolValue")
								local v538 = v537
								if v537 then
									v538 = v534.Value == true
								end
								if v538 then
									local v539 = v534.Name
									local v540 = v539:lower()
									local v541 = "tackle"
									local v542 = v540:find(v541)
									local v543 = v542
									if not v542 then
										local v544 = v540:find("slide")
										local v545 = v544
										local v546 = v544
										if not v545 then
											local v547 = "steal"
											v546 = v540:find(v547)
										end
										v543 = v546
									end
									if v543 then
										return true
									end
								end
							end
						end
					end
				end
				local v548 = "Humanoid"
				local v549 = v470:FindFirstChildOfClass(v548)
				local v550 = v549
				if v549 then
					local v551 = { pairs(trim_nils(v550:GetPlayingAnimationTracks())) }
					for v552, v553 in v551[1], v551[2], v551[3] do
						if v553.IsPlaying then
							local v554 = v553.Name
							local v555 = v554:lower()
							local v556 = v553.Animation
							local v557 = v556
							local v558 = v556
							if v557 then
								v558 = v553.Animation.AnimationId
							end
							local v559 = v558
							local v560 = v558
							if not v559 then
								v560 = ""
							end
							local v561 = v560:lower()
							local v563 = v561
							local v564 = v555:find("tackle")
							local v565 = v564
							local v566 = v564
							if not v565 then
								local v567 = v555:find("slide")
								local v568 = v567
								if not v567 then
									local v569 = v555:find("steal")
									local v570 = v569
									local v571 = v569
									if not v570 then
										local v572 = v555:find("take")
										local v573 = v572
										if not v572 then
											local v574 = "trip"
											local v575 = v555:find(v574)
											local v576 = v575
											local v577 = v575
											if not v576 then
												local v578 = v563:find("tackle")
												local v579 = v578
												if not v578 then
													local v582 = v563:find("slide")
													local v583 = v582
													local v584 = v582
													if not v583 then
														local v585 = "steal"
														v584 = v563:find(v585)
													end
													v579 = v584
												end
												v577 = v579
											end
											v573 = v577
										end
										v571 = v573
									end
									v568 = v571
								end
								v566 = v568
							end
							if v566 then
								return true
							end
						end
					end
				end
			end
		end
	end
	return false
end
v411 = function(a21)
	local v586 = a21
	local v587 = not a21
	local v588 = v587
	if not v587 then
		v588 = v586 == v191
	end
	if v588 then
		return false
	end
	local v589 = v191.Team
	local v590 = v589
	if v589 then
		v590 = v586.Team
	end
	if v590 then
		return v191.Team ~= v586.Team
	end
	local v591 = v191.TeamColor
	local v592 = v591
	if v591 then
		v592 = v586.TeamColor
	end
	if v592 then
		return v191.TeamColor ~= v586.TeamColor
	end
	return false
end
local function v593(a22)
	local v594 = a22
	local v595 = not a22
	local v596 = v595
	if not v595 then
		local v597 = not v191.Character
		local v598 = v597
		if not v597 then
			local v599 = v191.Character
			local v600 = "HumanoidRootPart"
			v598 = not v599:FindFirstChild(v600)
		end
		v596 = v598
	end
	if v596 then
		return false
	end
	if (v191.Character.HumanoidRootPart.Position - v594.Position).Magnitude <= 7.5 then
		return true
	end
	local v601 = v594:FindFirstChild("playerWeld")
	local v602 = v601
	if v601 then
		v602 = v594.playerWeld.Value == v191
	end
	if v602 then
		return true
	end
	local v605 = v594:FindFirstChild("creator")
	local v606 = v605
	if v605 then
		v606 = v594.creator.Value == v191
	end
	if v606 then
		return true
	end
	return false
end
local v607 = v412
local function v608(a23)
	local v609 = a23
	if not a23 then
		return nil
	end
	local v610 = nil
	local v611 = 15
	local v612 = pairs
	local v613 = game
	local v616 = v613:GetService("Players")
	local v617, v618, v619 = v612(trim_nils(v616:GetPlayers()))
	for v620, v621 in v617, v618, v619 do
		local v622 = v621.Character
		local v623 = v622
		local v624 = v622
		if v623 then
			local v625 = v621.Character
			local v626 = "HumanoidRootPart"
			v624 = v625:FindFirstChild(v626)
		end
		if v624 then
			local v627 = (v621.Character.HumanoidRootPart.Position - v609.Position).Magnitude
			local v628 = v627
			if v627 < v611 then
				v610 = v621
				v611 = v628
			end
		end
	end
	return v610
end
local v629 = v593
local v630 = v608
local v631 = v440
local function v632(a24)
	local v633 = a24
	if not a24 then
		return false
	end
	local v634 = v633.AssemblyLinearVelocity
	local v635 = v634
	if v634.Magnitude < 4 then
		return false
	end
	local v636 = workspace
	local v639 = v636:FindFirstChild("HomeGoal")
	local v640 = workspace
	local v641 = "AwayGoal"
	local v642 = { v639, v640:FindFirstChild(v641) }
	local v643 = pairs
	local v644 = workspace
	local v645, v646, v647 = v643(v644:GetChildren())
	for v648, v649 in v645, v646, v647 do
		local v650 = v649.Name == "HomeGoal"
		local v651 = v650
		if not v650 then
			v651 = v649.Name == "AwayGoal"
		end
		local v652 = v651
		if v651 then
			v652 = not table.find(v642, v649)
		end
		if v652 then
			table.insert(v642, v649)
		end
	end
	local v653 = v633.Position
	local v654 = v635.Unit
	local v655, v656, v657 = pairs(v642)
	for v658, v659 in v655, v656, v657 do
		local v660 = v631(v659)
		if v660 then
			local v661 = v660 - v653
			local v662 = v661
			if v661.Magnitude < 250 then
				local v663 = v662.Unit
				if v654:Dot(v663) > 0.45 then
					return true
				end
			end
		end
	end
	return false
end
local function v664(a25)
	local v665 = 999999
	local v666 = a25
	local v667 = workspace
	local v668 = "HomeGoal"
	local v669 = v667:FindFirstChild(v668)
	local v670 = workspace
	local v671 = "AwayGoal"
	local v672 = { v669, v670:FindFirstChild(v671) }
	local v673 = pairs
	local v674 = workspace
	local v675, v676, v677 = v673(v674:GetChildren())
	for v678, v679 in v675, v676, v677 do
		local v680 = v679.Name == "HomeGoal"
		local v681 = v680
		local v682 = v680
		if not v681 then
			v682 = v679.Name == "AwayGoal"
		end
		local v683 = v682
		if v682 then
			v683 = not table.find(v672, v679)
		end
		if v683 then
			table.insert(v672, v679)
		end
	end
	local v684, v685, v686 = pairs(v672)
	for v687, v688 in v684, v685, v686 do
		local v689 = v631(v688)
		if v689 then
			local v690 = (v689 - v666).Magnitude
			local v691 = v690
			if v690 < v665 then
				v665 = v691
			end
		end
	end
	return v665
end
local function v692(a26)
	local v693 = a26
	if not a26 then
		return false
	end
	local v694 = "playerWeld"
	local v695 = v693:FindFirstChild(v694)
	local v696 = v695
	local v697 = v695
	if not v696 then
		local v698 = v693:FindFirstChild("Weld")
		local v699 = v698
		local v700 = v698
		if not v699 then
			local v701 = "Hold"
			v700 = v693:FindFirstChild(v701)
		end
		v697 = v700
	end
	if v697 then
		return false
	end
	if v693.AssemblyLinearVelocity.Magnitude < 5 then
		return false
	end
	return true
end
local v702 = v446
local v703 = v388
local function v704()
	pcall(function()
		local v705 = v216
		local v706 = "Deke"
		v705:FireServer(v706)
	end)
	pcall(function()
		local v707 = v216
		v707:FireServer("Dribble")
	end)
	local v708 = v210.TouchEnabled
	local v709 = v708
	if v708 then
		v709 = not v210.KeyboardEnabled
	end
	if not v709 then
		v703(Enum.KeyCode.V)
	else
		local v710 = v191
		local v711 = "PlayerGui"
		local v712 = v710:FindFirstChild(v711)
		local v713 = v712
		local v714 = nil
		if v712 then
			local v715, v716, v717 = pairs(v713:GetDescendants())
			for v718, v719 in v715, v716, v717 do
				local v720 = v719.Name == "Deke"
				local v721 = v720
				if not v720 then
					local v722 = v719.Name == "Dribble"
					local v723 = v722
					local v724 = v722
					if not v723 then
						v724 = v719.Name == "Skill"
					end
					v721 = v724
				end
				if v721 then
					v714 = v719
					break
				end
			end
		end
		local v725 = v714
		local v726 = v725
		local v727 = v725
		if v726 then
			v727 = firesignal
		end
		if v727 then
			pcall(function()
				firesignal(v714.MouseButton1Click)
			end)
			pcall(function()
				firesignal(v714.TouchTap)
			end)
		end
	end
end
local function v728()
	local v729 = v210.TouchEnabled
	local v730 = v729
	if v729 then
		v730 = not v210.KeyboardEnabled
	end
	if not v730 then
		v703(Enum.KeyCode.F)
	else
		local v731 = v191
		local v732 = "PlayerGui"
		local v733 = v731:FindFirstChild(v732)
		local v734 = v733
		local v735 = nil
		if v733 then
			local v736, v737, v738 = pairs(v734:GetDescendants())
			for v739, v740 in v736, v737, v738 do
				if v740.Name == "PowerShoot" then
					v735 = v740
					break
				end
			end
		end
		local v741 = v735
		local v742 = v741
		if v741 then
			v742 = firesignal
		end
		if v742 then
			pcall(function()
				firesignal(v735.MouseButton1Click)
			end)
			pcall(function()
				firesignal(v735.TouchTap)
			end)
		else
			v703(Enum.KeyCode.F)
		end
	end
end
local function v743(a27, a28)
	local v744 = a27
	local v745 = v210
	local v747 = a28
	local v748 = v745.TouchEnabled
	local v749 = v748
	if v748 then
		v749 = not v210.KeyboardEnabled
	end
	if not v749 then
		local v750 = v744 == "Left"
		local v751 = v750
		if v750 then
			v751 = Enum.KeyCode.Q
		end
		local v752 = v751
		if not v751 then
			local v753 = v744 == "Right"
			local v754 = v753
			local v755 = v753
			if v754 then
				v755 = Enum.KeyCode.E
			end
			local v756 = v755
			if not v755 then
				v756 = Enum.KeyCode.X
			end
			v752 = v756
		end
		local v757 = v747
		local v758 = v752
		if v757 then
			pcall(function()
				local v759 = v208
				local v760 = Enum.KeyCode
				v759:SendKeyEvent(true, v760.Space, false, game)
				local v761 = v208
				v761:SendKeyEvent(true, v758, false, game)
				local v762 = v208
				v762:SendKeyEvent(false, v758, false, game)
				local v763 = v208
				local v764 = Enum.KeyCode.Space
				v763:SendKeyEvent(false, v764, false, game)
			end)
		else
			v703(v758)
		end
	else
		local v765 = v191
		local v766 = v765:FindFirstChild("PlayerGui")
		local v767 = v766
		if not v766 then
			return
		end
		local v768 = v767:FindFirstChild("MobileCTRL")
		local v769 = v768
		local v770 = v768
		local v771 = v768
		if v770 then
			v771 = v769:FindFirstChild("TouchControlFrame")
		end
		local v772 = v771
		local v773 = v771
		if v772 then
			v773 = v772:FindFirstChild("JumpButton")
		end
		local v774 = v747
		local v775 = v773
		if v774 then
			local v776 = v191.Character
			local v777 = v776
			local v778 = v776
			if v777 then
				local v779 = v191.Character
				v778 = v779:FindFirstChild("Humanoid")
			end
			if v778 then
				v191.Character.Humanoid.Jump = true
			end
			local v782 = v775
			local v783 = v782
			if v782 then
				v783 = firesignal
			end
			if v783 then
				pcall(function()
					firesignal(v775.MouseButton1Click)
				end)
				pcall(function()
					firesignal(v775.TouchTap)
				end)
			end
		end
		local v784 = v775
		local v785 = v784
		if v784 then
			local v786 = v775
			v785 = v786:FindFirstChild(v744 .. "Dive")
		end
		local v787 = v785
		local v788 = v787
		local v789 = v788
		local v790 = v788
		if v789 then
			v790 = firesignal
		end
		if v790 then
			pcall(function()
				firesignal(v787.MouseButton1Click)
			end)
			pcall(function()
				firesignal(v787.TouchTap)
			end)
		end
	end
end
local function v791()
	local v792 = v210.TouchEnabled
	local v793 = v792
	if v792 then
		v793 = not v210.KeyboardEnabled
	end
	if not v793 then
		v703(Enum.KeyCode.E)
	else
		local v794 = v191
		local v795 = "PlayerGui"
		local v796 = v794:FindFirstChild(v795)
		local v797 = v796
		local v798 = v796
		local v799 = v796
		if v798 then
			local v800 = "MobileCTRL"
			v799 = v797:FindFirstChild(v800)
		end
		local v801 = v799
		local v802 = v799
		if v801 then
			local v803 = "TouchControlFrame"
			v802 = v801:FindFirstChild(v803)
		end
		local v804 = v802
		local v805 = v802
		local v806 = v802
		if v805 then
			local v807 = "JumpButton"
			v806 = v804:FindFirstChild(v807)
		end
		local v808 = v806
		local v809 = v806
		if v808 then
			local v810 = "Tackle"
			v809 = v808:FindFirstChild(v810)
		end
		local v811 = v809
		if v811 then
			if firesignal then
				pcall(function()
					firesignal(v811.MouseButton1Click)
				end)
				pcall(function()
					firesignal(v811.TouchTap)
				end)
			end
		else
			v703(Enum.KeyCode.E)
		end
	end
end
local v812 = v704
local v813 = v743
local v814 = v341
local v815 = v314
local v816 = nil
do
	local function v817()
		v139()
		local v818 = game
		local v819 = "CoreGui"
		local v820 = v818:GetService(v819)
		if gethui then
			v820 = gethui()
		end
		local v821 = Instance.new("ScreenGui")
		v821.Name = "vyralShootButtonGui"
		v821.ResetOnSpawn = false
		pcall(function()
			v821.Parent = v820
		end)
		if not v821.Parent then
			local v822 = v821
			local v823 = "Parent"
			local v824 = v191
			v822[v823] = v824:WaitForChild("PlayerGui")
		end
		local v825 = Instance.new("TextButton")
		v825.Name = "ShootBtn"
		v825.Size = UDim2.new(0, 80, 0, 80)
		v825.Position = UDim2.new(1, -145, 0.5, -40)
		v825.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
		v825.Text = "SHOOT"
		v825.TextColor3 = Color3.fromRGB(255, 255, 255)
		v825.TextSize = 16
		v825.Font = Enum.Font.SourceSansBold
		v825.Active = true
		v825.Draggable = true
		v825.Parent = v821
		local v826 = Instance.new("UICorner")
		v826.CornerRadius = UDim.new(1, 0)
		v826.Parent = v825
		local v827 = Instance.new("UIStroke")
		v827.Color = Color3.fromRGB(255, 255, 255)
		v827.Thickness = 2
		v827.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
		v827.Parent = v825
		local function v829()
			local v830 = v607()
			local v831 = v191.Character
			local v832 = v831
			if not v831 then
				return
			end
			if v296 == "Power Shoot" then
				v816()
			elseif v296 == "Normal Shoot" then
				v814(v830, v832)
			elseif v296 == "Curve Shot" then
				v815(v830, v832)
			end
		end
		local v833 = v825.MouseButton1Click
		v833:Connect(v829)
		local v834 = v825.TouchTap
		v834:Connect(v829)
		v138 = v821
	end
	v816 = v728
	local v835 = v817
	task.spawn(function()
		while task.wait(0.5) and getgenv().Tawxm_Loaded do
			pcall(function()
				local v836 = v191
				local v837 = v836:FindFirstChild("PlayerGui")
				local v838 = v837
				if v837 then
					local v841 = v838:FindFirstChild("TouchGui")
					local v842 = v841
					local v843 = v841
					if v841 then
						v843 = not v842.Enabled
					end
					if v843 then
						v842.Enabled = true
					end
				end
			end)
		end
	end)
	local v844 = v191.Idled
	local v845 = v844:Connect(function()
		if v289 then
			local v846 = v206
			local v847 = Vector2.new(0, 0)
			v846:Button2Down(v847, workspace.CurrentCamera.CFrame)
			task.wait(1)
			local v848 = v206
			local v849 = Vector2.new(0, 0)
			local v850 = workspace.CurrentCamera.CFrame
			v848:Button2Up(v849, v850)
		end
	end)
	table.insert(v137, v845)
	local v851 = "name"
	local v852 = "Auto GK 7v7 (BETA)"
	v173:CreateToggle({
		[v851] = v852,
		flag = "GK7v7",
		callback = function(a29)
			v274 = a29
		end,
	})
	v173:CreateToggle({
		name = "Auto GK 4v4 (BETA)",
		flag = "GK4v4",
		callback = function(a30)
			v275 = a30
		end,
	})
	local v855 = "name"
	local v856 = "Save Position"
	local v857 = "callback"
	v173:CreateButton({
		[v855] = v856,
		[v857] = function()
			local v858 = v191.Character
			local v859 = v858
			local v860 = v858
			local v861 = v858
			if v860 then
				v861 = v859:FindFirstChild("HumanoidRootPart")
			end
			if v861 then
				v277 = v859.HumanoidRootPart.CFrame
				local v864 = v277.Position
				local v865 = v153
				local v866 = {
					title = "Location Saved",
					content = string.format("Coordinates: %.1f, %.1f, %.1f", v864.X, v864.Y, v864.Z),
					duration = 5,
				}
				v865:Notify(v866)
			end
		end,
	})
	local v867 = "name"
	local v868 = "Return to that location after dive"
	local v869 = "flag"
	v173:CreateToggle({
		[v867] = v868,
		[v869] = "ReturnLoc",
		callback = function(a31)
			v276 = a31
		end,
	})
	local v872 = nil
	local v873 = {
		name = "Auto Shoot",
		flag = "AutoShootToggle",
		callback = function(a32)
			local v874 = a32
			local v875 = a32
			if a32 then
				v875 = not v296
			end
			if v875 then
				v295 = false
				local v876 = v153
				local v877 = "title"
				local v878 = "Auto Shoot"
				local v879 = "content"
				local v880 = "Please choose a shooting style"
				v876:Notify({ [v877] = v878, [v879] = v880, duration = 3 })
				task.spawn(function()
					pcall(function()
						local v881 = v872
						v881:Set(false)
					end)
				end)
			else
				v295 = v874
			end
		end,
	}
	v872 = v177:CreateToggle(v873)
	local v882 = "name"
	local v883 = "Shooting Style"
	local v884 = "options"
	local v885 = { "Normal Shoot", "Power Shoot", "Curve Shot" }
	local v886 = "currentoption"
	local v887 = "multipleoptions"
	local v888 = "flag"
	local v889 = "ShootingStyleDropdown"
	local v890 = "callback"
	v177:CreateDropdown({
		[v882] = v883,
		[v884] = v885,
		[v886] = {},
		[v887] = false,
		[v888] = v889,
		[v890] = function(a33)
			local v891 = a33
			if type(a33) == "table" then
				v296 = v891[1]
			else
				v296 = v891
			end
		end,
	})
	local v892 = "name"
	local v893 = "Show Shoot Button"
	local v894 = "flag"
	v177:CreateToggle({
		[v892] = v893,
		[v894] = "ShowShootButtonToggle",
		callback = function(a34)
			v298 = a34
			if a34 then
				v835()
			else
				v139()
			end
		end,
	})
	local v895 = "name"
	local v896 = "Auto Skill"
	local v897 = "flag"
	local v898 = "AutoSkillToggle"
	v177:CreateToggle({
		[v895] = v896,
		[v897] = v898,
		callback = function(a35)
			v299 = a35
			v301 = false
		end,
	})
end
do
	local v901 = "name"
	v177:CreateToggle({
		[v901] = "Auto Bicycle Kick 4v4 (BETA)",
		flag = "AutoBicycleKick4v4Toggle",
		callback = function(a36)
			v302 = a36
		end,
	})
	local v904 = "name"
	v177:CreateToggle({
		[v904] = "Auto Bicycle Kick 7v7 (BETA)",
		flag = "AutoBicycleKick7v7Toggle",
		callback = function(a37)
			v304 = a37
		end,
	})
	local v905 = "name"
	local v906 = "Auto Tackle"
	local v907 = "flag"
	local v908 = "TackleToggle"
	v177:CreateToggle({
		[v905] = v906,
		[v907] = v908,
		callback = function(a38)
			v279 = a38
		end,
	})
	local v909 = "name"
	local v910 = "Tackle Range"
	local v911 = "range"
	local v912 = "increment"
	local v913 = "suffix"
	local v914 = "Studs"
	local v915 = "currentvalue"
	local v916 = "flag"
	local v917 = "TackleRange"
	v177:CreateSlider({
		[v909] = v910,
		[v911] = { 1, 25 },
		[v912] = 1,
		[v913] = v914,
		[v915] = 10,
		[v916] = v917,
		callback = function(a39)
			v280 = a39
		end,
	})
	local v918 = "name"
	v177:CreateToggle({
		[v918] = "Reach",
		flag = "ReachToggle",
		callback = function(a40)
			v282 = a40
		end,
	})
	local v921 = "name"
	v177:CreateSlider({
		[v921] = "Reach Range",
		range = { 35, 65 },
		increment = 1,
		suffix = "Studs",
		currentvalue = 35,
		flag = "ReachRange",
		callback = function(a41)
			v283 = a41
		end,
	})
	local v922 = "name"
	local v923 = "Show Hitbox"
	local v924 = "flag"
	v177:CreateToggle({
		[v922] = v923,
		[v924] = "ShowHitboxToggle",
		callback = function(a42)
			v284 = a42
		end,
	})
	local v927 = "name"
	local v928 = "Auto Dribble"
	local v929 = "flag"
	local v930 = "DribbleToggle"
	v177:CreateToggle({
		[v927] = v928,
		[v929] = v930,
		callback = function(a43)
			v286 = a43
		end,
	})
	local v931 = "name"
	local v932 = "Dribble Range"
	local v933 = "range"
	local v934 = "increment"
	local v935 = "suffix"
	local v936 = "Studs"
	local v937 = "currentvalue"
	local v938 = "flag"
	local v939 = "DribbleRange"
	local v940 = "callback"
	v177:CreateSlider({
		[v931] = v932,
		[v933] = { 1, 25 },
		[v934] = 1,
		[v935] = v936,
		[v937] = 12,
		[v938] = v939,
		[v940] = function(a44)
			v287 = a44
		end,
	})
end
do
	local v941 = "name"
	local v942 = "Anti AFK"
	local v943 = "flag"
	local v944 = "AntiAFKToggle"
	v177:CreateToggle({
		[v941] = v942,
		[v943] = v944,
		callback = function(a45)
			v289 = a45
		end,
	})
	local v947 = {
		name = "Fix Lag",
		callback = function()
			pcall(function()
				local v948 = workspace
				local v949 = v948:FindFirstChildOfClass("Terrain")
				local v950 = v949
				if v949 then
					v950.WaterWaveSize = 0
					v950.WaterWaveSpeed = 0
					v950.WaterReflectance = 0
					v950.WaterTransparency = 0
				end
				local v951 = game
				v951:GetService("Lighting").GlobalShadows = false
				local v954 = game
				v954:GetService("Lighting").FogEnd = 9000000000
				settings().Rendering.QualityLevel = 1
				task.spawn(function()
					local v955 = 0
					local v956 = pairs
					local v957 = workspace
					local v958, v959, v960 = v956(v957:GetDescendants())
					for v961, v962 in v958, v959, v960 do
						local v965 = v962:IsA("Part")
						local v966 = v965
						if not v965 then
							local v967 = "UnionOperation"
							local v968 = v962:IsA(v967)
							local v969 = v968
							local v970 = v968
							if not v969 then
								local v973 = v962:IsA("MeshPart")
								local v974 = v973
								local v975 = v973
								if not v974 then
									local v976 = v962:IsA("CornerWedgePart")
									local v977 = v976
									local v978 = v976
									if not v977 then
										v978 = v962:IsA("WedgePart")
									end
									v975 = v978
								end
								v970 = v975
							end
							v966 = v970
						end
						if v966 then
							v962.Material = Enum.Material.SmoothPlastic
							v962.Reflectance = 0
						else
							local v981 = v962:IsA("Decal")
							local v982 = v981
							if not v981 then
								local v983 = "Texture"
								v982 = v962:IsA(v983)
							end
							if v982 then
								v962:Destroy()
							else
								local v984 = v962:IsA("ParticleEmitter")
								local v985 = v984
								local v986 = v984
								if not v985 then
									local v987 = "Trail"
									local v988 = v962:IsA(v987)
									local v989 = v988
									if not v988 then
										local v990 = "Smoke"
										local v991 = v962:IsA(v990)
										local v992 = v991
										local v993 = v991
										if not v992 then
											local v994 = "Fire"
											local v995 = v962:IsA(v994)
											local v996 = v995
											local v997 = v995
											if not v996 then
												local v998 = "Sparkles"
												v997 = v962:IsA(v998)
											end
											v993 = v997
										end
										v989 = v993
									end
									v986 = v989
								end
								if v986 then
									v962.Enabled = false
								else
									local v999 = "PostEffect"
									if v962:IsA(v999) then
										v962.Enabled = false
									end
								end
							end
						end
						local v1000 = v955 + 1
						v955 = v1000
						if v1000 % 150 == 0 then
							task.wait()
						end
					end
				end)
			end)
			local v1001 = v153
			local v1002 = { title = "Settings", content = "Fix Lag Applied!", duration = 3 }
			v1001:Notify(v1002)
		end,
	}
	v179:CreateButton(v947)
	local v1003 = "name"
	local v1004 = "Full Bright"
	local v1005 = "flag"
	local v1006 = "FullBrightToggle"
	local v1007 = "callback"
	v179:CreateToggle({
		[v1003] = v1004,
		[v1005] = v1006,
		[v1007] = function(a46)
			v294 = a46
		end,
	})
	local v1008 = "name"
	local v1009 = "Hop Server"
	local v1010 = "callback"
	v179:CreateButton({
		[v1008] = v1009,
		[v1010] = function()
			pcall(function()
				local v1011 = v201
				local v1012 = game
				local v1013 = "https://games.roblox.com/v1/games/"
				local v1014 = game.PlaceId
				local v1015 = "/servers/Public?sortOrder=Asc&limit=100"
				local v1016, v1017, v1018 = ipairs(v1011:JSONDecode(trim_nils(v1012:HttpGet(v1013 .. v1014 .. v1015))).data)
				for v1019, v1020 in v1016, v1017, v1018 do
					local v1021 = v1020.playing < v1020.maxPlayers
					local v1022 = v1021
					local v1023 = v1021
					if v1022 then
						v1023 = v1020.id ~= game.JobId
					end
					if v1023 then
						local v1024 = v197
						v1024:TeleportToPlaceInstance(game.PlaceId, v1020.id, v191)
						break
					end
				end
			end)
		end,
	})
	local v1027 = {
		name = "Hop Server Low Player",
		callback = function()
			pcall(function()
				local v1028 = v201
				local v1029 = game
				local v1030 = "https://games.roblox.com/v1/games/"
				local v1031 = game.PlaceId
				local v1032 = "/servers/Public?sortOrder=Asc&limit=100"
				local v1033 = v1028:JSONDecode(trim_nils(v1029:HttpGet(v1030 .. v1031 .. v1032))).data
				local v1034 = nil
				local v1035, v1036, v1037 = ipairs(v1033)
				for v1038, v1039 in v1035, v1036, v1037 do
					local v1040 = v1039.playing < v1039.maxPlayers
					local v1041 = v1040
					if v1040 then
						v1041 = v1039.id ~= game.JobId
					end
					if v1041 then
						local v1042 = not v1034
						local v1043 = v1042
						if not v1042 then
							v1043 = v1039.playing < v1034.playing
						end
						if v1043 then
							v1034 = v1039
						end
					end
				end
				if v1034 then
					local v1044 = v197
					local v1045 = game.PlaceId
					local v1046 = v1034.id
					v1044:TeleportToPlaceInstance(v1045, v1046, v191)
				end
			end)
		end,
	}
	v179:CreateButton(v1027)
	local function v1047()
		if v290 then
			pcall(function()
				local v1048 = v219
				local v1049 = BrickColor.new
				v1048:FireServer(v1049("Bright blue"), "Player")
			end)
		end
		if v291 then
			pcall(function()
				local v1050 = v219
				v1050:FireServer(BrickColor.new("Bright blue"), "Goalie")
			end)
		end
		if v292 then
			pcall(function()
				local v1051 = v219
				local v1052 = BrickColor.new("Earth green")
				v1051:FireServer(v1052, "Player")
			end)
		end
		if v293 then
			pcall(function()
				local v1053 = v219
				local v1054 = BrickColor.new("Earth green")
				v1053:FireServer(v1054, "Goalie")
			end)
		end
		if v294 then
			local v1057 = game
			local v1058 = v1057:GetService("Lighting")
			v1058.Ambient = Color3.fromRGB(255, 255, 255)
			v1058.Brightness = 2
			v1058.ClockTime = 14
			v1058.FogEnd = 10000000000
			v1058.GlobalShadows = false
		end
		local v1059 = v607()
		local v1060 = v191.Character
		local v1061 = not v1060
		local v1062 = v1061
		local v1063 = v1061
		if not v1062 then
			local v1064 = v1060
			v1063 = not v1064:FindFirstChild("HumanoidRootPart")
		end
		if v1063 then
			return
		end
		local v1065 = v1060.HumanoidRootPart
		local v1066 = v1060
		local v1067 = v1066:FindFirstChildOfClass("Humanoid")
		if v282 then
			local v1068 = not v285
			local v1069 = v1068
			local v1070 = v1068
			if not v1069 then
				local v1071 = not v285.Parent
				local v1072 = v1071
				if not v1071 then
					v1072 = v285.Parent ~= v1060
				end
				v1070 = v1072
			end
			if v1070 then
				if v285 then
					pcall(function()
						local v1073 = v285
						v1073:Destroy()
					end)
				end
				v285 = Instance.new("Part")
				v285.Name = "TawxmHitbox"
				v285.CanCollide = false
				v285.Anchored = false
				v285.Massless = true
				v285.Parent = v1060
				local v1074 = Instance.new("Weld")
				v1074.Part0 = v1065
				v1074.Part1 = v285
				v1074.C0 = CFrame.new(0, 0, 0)
				v1074.Parent = v285
				local v1075 = firetouchinterest
				local v1076 = v1075
				if v1075 then
					local v1077 = v1065
					v1076 = v1077:FindFirstChild("TouchInterest")
				end
				if v1076 then
					local v1080 = v285.Touched
					v1080:Connect(function(a47)
						local v1081 = a47
						local v1082 = v1081
						local v1083 = v1082
						if v1082 then
							local v1084 = v1081.Name
							v1083 = v1084:lower() == "ball"
						end
						if v1083 then
							pcall(function()
								firetouchinterest(v1065, v1081, 0)
								firetouchinterest(v1065, v1081, 1)
							end)
						end
					end)
				end
			end
			v285.Size = Vector3.new(v283, v283, v283)
			if v284 then
				v285.Transparency = 0.7
				v285.Color = Color3.fromRGB(255, 0, 0)
				v285.Material = Enum.Material.SmoothPlastic
			else
				v285.Transparency = 1
			end
		elseif v285 then
			pcall(function()
				local v1085 = v285
				v1085:Destroy()
			end)
			v285 = nil
		end
		local v1086 = v629(v1059)
		local v1087 = v299
		local v1088 = v1087
		if v1087 then
			v1088 = v1086
		end
		if v1088 then
			if v664(v1065.Position) > 85 then
				v301 = false
				if tick() - v300 >= 0.5 then
					v300 = tick()
					task.spawn(function()
						local v1089 = v222()
						if v1089 then
							local v1090 = workspace.CurrentCamera
							local v1091 = v1090
							local v1092 = v1090
							if v1090 then
								v1092 = v1091.CFrame.LookVector
							end
							local v1093 = v1092
							local v1094 = v1092
							if not v1093 then
								v1094 = v1065.CFrame.LookVector
							end
							local v1095 = v1094
							local v1096 = Vector3.new((math.random() - 0.5) * 0.1, 0, (math.random() - 0.5) * 0.1)
							v1065.CFrame = v1065.CFrame * CFrame.new(v1096)
							local v1097 = v1095 * (100 + math.random(-10, 10))
							local v1098 = 0.08 + math.random(-2, 2) * 0.005
							local v1099 = nil
							local function v1100()
								local v1101 = v1089
								local v1102 = v1095
								local v1103 = v1059.CFrame
								local v1104 = v1099
								local v1105 = v1097
								local v1106 = "None"
								v1101:FireServer(v1102, v1103, v1104, v1105, false, false, v1106, false, false, "Right")
							end
							v1099 = v1098
							pcall(v1100)
						end
					end)
				end
			elseif not v301 then
				v301 = true
				pcall(function()
					local v1109 = v153
					local v1110 = { title = "Auto Skill", content = "Auto Skill Stop", duration = 3 }
					v1109:Notify(v1110)
				end)
			end
		else
			v301 = false
		end
		local v1111 = v302
		local v1112 = v1111
		if not v1111 then
			v1112 = v304
		end
		local v1113 = v1112
		if v1112 then
			v1113 = v1059
		end
		if v1113 then
			local v1114 = v1059
			local v1115 = v1114:FindFirstChild("playerWeld")
			local v1116 = v1115
			if not v1115 then
				local v1117 = v1059
				local v1118 = v1117:FindFirstChild("Weld")
				local v1119 = v1118
				if not v1118 then
					local v1120 = v1059
					local v1121 = "Hold"
					v1119 = v1120:FindFirstChild(v1121)
				end
				v1116 = v1119
			end
			if not v1116 then
				local v1122 = v1059.AssemblyLinearVelocity
				local v1123 = v1059.Position.Y - v1065.Position.Y
				local v1124 = (Vector2.new(v1059.Position.X, v1059.Position.Z) - Vector2.new(v1065.Position.X, v1065.Position.Z)).Magnitude
				local v1125 = v1122.Y <= 2
				local v1126 = v1125
				if v1125 then
					v1126 = v1124 <= 10
				end
				if v1126 then
					local v1127 = v302
					local v1128 = v1127
					local v1129 = v1127
					if v1128 then
						v1129 = not v303
					end
					if v1129 then
						local v1130 = v1123 >= 1
						local v1131 = v1130
						local v1132 = v1130
						if v1131 then
							v1132 = v1123 <= 15
						end
						if v1132 then
							v303 = true
							local v1133 = v216
							local v1134 = "BicycleKick"
							v1133:FireServer(v1134)
							task.spawn(function()
								task.wait(0.3)
								v303 = false
							end)
						end
					end
					local v1135 = v304
					local v1136 = v1135
					local v1137 = v1135
					if v1136 then
						v1137 = not v305
					end
					if v1137 then
						local v1138 = v1123 >= 2
						local v1139 = v1138
						if v1138 then
							v1139 = v1123 <= 18
						end
						if v1139 then
							v305 = true
							if v1067 then
								pcall(function()
									v1067.UseJumpPower = false
									v1067.JumpHeight = 50
								end)
								v1067.Jump = true
							end
							local v1140 = v216
							local v1141 = "BicycleKick"
							v1140:FireServer(v1141)
							task.spawn(function()
								task.wait(0.3)
								v305 = false
							end)
						end
					end
				end
			end
		end
		if v1086 then
			local v1142 = v295
			local v1143 = v1142
			local v1144 = v1142
			if v1143 then
				v1144 = not v297
			end
			if v1144 then
				local v1145 = v1060
				local v1146 = "Bools"
				local v1147 = v1145:FindFirstChild(v1146)
				local v1148 = v1147
				if v1147 then
					local v1149 = v1147:FindFirstChild("Debounce")
					local v1150 = v1149
					local v1151 = v1149
					if v1150 then
						v1151 = v1147.Debounce.Value
					end
					v1148 = v1151
				end
				local v1152 = v1147
				local v1153 = v1147
				if v1152 then
					local v1154 = v1147:FindFirstChild("Tackled")
					local v1155 = v1154
					local v1156 = v1154
					if v1155 then
						v1156 = v1147.Tackled.Value
					end
					v1153 = v1156
				end
				local v1157 = v1147
				local v1158 = v1147
				if v1157 then
					local v1161 = v1147:FindFirstChild("Tackling")
					local v1162 = v1161
					if v1161 then
						v1162 = v1147.Tackling.Value
					end
					v1158 = v1162
				end
				local v1163 = not v1148
				local v1164 = v1163
				if v1163 then
					local v1165 = not v1153
					local v1166 = v1165
					if v1165 then
						v1166 = not v1158
					end
					v1164 = v1166
				end
				if v1164 and v664(v1065.Position) <= 100 then
					v297 = true
					task.spawn(function()
						if v296 == "Power Shoot" then
							v816()
						elseif v296 == "Normal Shoot" then
							v814(v1059, v1060)
						elseif v296 == "Curve Shot" then
							v815(v1059, v1060)
						end
						task.wait(1.5)
						v297 = false
					end)
				end
			end
		end
		local v1167 = v279
		local v1168 = v1167
		local v1169 = v1167
		if v1168 then
			local v1170 = v1059
			local v1171 = v1170
			if v1170 then
				v1171 = not v1086
			end
			v1169 = v1171
		end
		if v1169 then
			local v1172 = v630(v1059)
			local v1173 = v1172
			if v1172 then
				local v1174 = v411(v1172)
				local v1175 = v1174
				local v1176 = v1174
				if v1175 then
					local v1177 = v1172.Character
					local v1178 = v1177
					if v1177 then
						local v1179 = v1172.Character
						local v1180 = "HumanoidRootPart"
						v1178 = v1179:FindFirstChild(v1180)
					end
					v1176 = v1178
				end
				v1173 = v1176
			end
			if v1173 then
				local v1181 = v1172.Character.HumanoidRootPart
				local v1182 = (v1181.Position - v1065.Position).Magnitude <= v280
				local v1183 = v1182
				local v1184 = v1182
				if v1183 then
					v1184 = not v281
				end
				if v1184 then
					v281 = true
					task.spawn(function()
						pcall(function()
							local v1185 = Vector3.new(v1181.Position.X, v1065.Position.Y, v1181.Position.Z)
							v1065.CFrame = CFrame.lookAt(v1065.Position, v1185)
						end)
						task.wait(0.01)
						v791()
						task.wait(0.5)
						v281 = false
					end)
				end
			end
		end
		local v1186 = v286
		local v1187 = v1186
		local v1188 = v1186
		if v1187 then
			local v1189 = v1059
			local v1190 = v1189
			if v1189 then
				v1190 = v1086
			end
			v1188 = v1190
		end
		if v1188 and v702(v287) and not v288 then
			v288 = true
			task.spawn(function()
				v812()
				task.wait(0.5)
				v288 = false
			end)
		end
		local v1191 = v274
		local v1192 = v1191
		if not v1191 then
			v1192 = v275
		end
		local v1193 = v1192
		if v1192 then
			local v1194 = v1059
			local v1195 = v1194
			if v1194 then
				v1195 = not v278
			end
			v1193 = v1195
		end
		if v1193 then
			local v1196 = (v1059.Position - v1065.Position).Magnitude
			local v1197 = v1059.AssemblyLinearVelocity
			local v1198 = v1197.Magnitude
			local v1199 = v1196 <= 50
			local v1200 = v1199
			if v1199 then
				local v1201 = v692(v1059)
				local v1202 = v1201
				if v1201 then
					v1202 = v632(v1059)
				end
				v1200 = v1202
			end
			if v1200 then
				local v1203 = v1197.Unit
				local v1204 = v1065.Position - v1059.Position
				local v1205 = v1204:Dot(v1203)
				if v1205 > 0 then
					local v1206 = v1205 / math.max(v1198, 1)
					local v1207 = v1206 > 0
					local v1208 = v1207
					local v1209 = v1207
					if v1208 then
						v1209 = v1206 <= 1.8
					end
					if v1209 then
						local v1210 = workspace.Gravity
						local v1211 = v1059.Position.X + v1197.X * v1206
						local v1212 = v1059.Position.Z + v1197.Z * v1206
						local v1213 = v1059.Position.Y + v1197.Y * v1206 - 0.5 * v1210 * v1206 ^ 2
						local v1214 = Vector3.new(v1211, v1213, v1212)
						local v1215 = v1065.CFrame
						local v1216 = v1215:PointToObjectSpace(v1214)
						local v1217 = v1060
						local v1218 = "Head"
						local v1219 = v1217:FindFirstChild(v1218)
						local v1220 = v1219
						if v1219 then
							v1220 = v1219.Position.Y
						end
						local v1221 = v1220
						if not v1220 then
							v1221 = v1065.Position.Y + 1.5
						end
						local v1222 = v1213 - v1221 >= 1.3
						local v1223 = math.abs(v1216.X)
						v278 = true
						task.spawn(function()
							pcall(function()
								if v1223 <= 2.2 then
									if v1222 then
										local v1224 = v210.TouchEnabled
										local v1225 = v1224
										local v1226 = v1224
										if v1225 then
											v1226 = not v210.KeyboardEnabled
										end
										if not v1226 then
											v703(Enum.KeyCode.Space)
										elseif v1067 then
											v1067.Jump = true
										end
									end
								else
									local v1227 = v1216.X < 0
									local v1228 = v1227
									local v1229 = v1227
									if v1228 then
										v1229 = "Left"
									end
									local v1230 = v1229
									if not v1229 then
										v1230 = "Right"
									end
									v813(v1230, v1222)
								end
								task.wait(0.35)
								local v1231 = v276
								local v1232 = v1231
								if v1231 then
									local v1233 = v277
									local v1234 = v1233
									if v1233 then
										local v1235 = v191.Character
										local v1236 = v1235
										if v1235 then
											local v1237 = v191.Character
											local v1238 = "HumanoidRootPart"
											v1236 = v1237:FindFirstChild(v1238)
										end
										v1234 = v1236
									end
									v1232 = v1234
								end
								if v1232 then
									v191.Character.HumanoidRootPart.CFrame = v277
								end
							end)
							v278 = false
						end)
					end
				end
			end
		end
	end
	local v1239 = v194.Heartbeat
	local v1240 = v1239:Connect(v1047)
	table.insert(v137, v1240)
end
