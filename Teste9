local E=getgenv and getgenv() or _G
if E.MM2 and E.MM2.kl then pcall(E.MM2.kl) end
local P,R=game:GetService("Players"),game:GetService("RunService")
local LP,WS=P.LocalPlayer,workspace
local S={cn={},alive=true,on=true,fl={S=true,M=true,I=true},fv=250,al=false,ad=300,af=150,sv=0.6,ap="Head",aw=true,sf=true,at="M",sa=false,db=false,wk=false,wv=32,jp=false,jv=70,ij=false,nq=false,fy=false,fsp=60,ag=false,aa=false,ar=false,fb=false,cz=false,cv=90}
E.MM2=S
local cn=S.cn
local function N(c,p,t)
	local o=Instance.new(c)
	for k,v in pairs(t or {}) do o[k]=v end
	o.Parent=p
	return o
end
S.N=N
pcall(function() R:UnbindFromRenderStep("ALmm2") end)
local function clr(r)
	pcall(function()
		local o=r:FindFirstChild("ESPmm2")
		while o do o:Destroy() o=r:FindFirstChild("ESPmm2") end
	end)
end
local pr
pcall(function() pr=(gethui and gethui()) or game:GetService("CoreGui") end)
pcall(function() clr(game:GetService("CoreGui")) end)
clr(LP:WaitForChild("PlayerGui"))
if pr then clr(pr) end
local sg=N("ScreenGui",nil,{Name="ESPmm2",ResetOnSpawn=false,IgnoreGuiInset=true})
if not (pr and pcall(function() sg.Parent=pr end)) then sg.Parent=LP:WaitForChild("PlayerGui") end
S.sg=sg
local fo=N("Folder",sg)
local fc=N("Frame",sg,{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.new(.5,0,.5,0),Size=UDim2.new(0,S.af*2,0,S.af*2),BackgroundTransparency=1,Visible=false})
N("UICorner",fc,{CornerRadius=UDim.new(1,0)})
S.fc=fc
S.fs=N("UIStroke",fc,{Color=Color3.new(1,1,1),Thickness=2})

local function rl(p)
	local c=p.Character
	local b=p:FindFirstChildOfClass("Backpack")
	local function h(n) return (c and c:FindFirstChild(n)) or (b and b:FindFirstChild(n)) end
	if h("Knife") then return "M" end
	if h("Gun") then return "S" end
	return "I"
end
S.rl=rl
local function sm()
	for _,p in ipairs(P:GetPlayers()) do
		if p~=LP and rl(p)=="M" then
			local c=p.Character
			local hr=c and c:FindFirstChild("HumanoidRootPart")
			local hm=c and c:FindFirstChildOfClass("Humanoid")
			if hr and hm and hm.Health>0 then return hr end
		end
	end
end

local cl={S=Color3.fromRGB(60,140,255),M=Color3.fromRGB(255,50,50),I=Color3.fromRGB(60,255,100),G=Color3.fromRGB(255,220,0)}
local nm={S="Xerife",M="Assassino",I="Inocente"}
local es={}
local function mk()
	local hl=N("Highlight",fo,{FillTransparency=.6,OutlineTransparency=0,DepthMode=Enum.HighlightDepthMode.AlwaysOnTop})
	local bg=N("BillboardGui",fo,{Size=UDim2.new(0,120,0,30),StudsOffset=Vector3.new(0,3.2,0),AlwaysOnTop=true})
	local tx=N("TextLabel",bg,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Font=Enum.Font.GothamBold,TextSize=13,TextStrokeTransparency=0})
	return {hl,bg,tx}
end
local function rm(p)
	local e=es[p]
	if e then e[1]:Destroy() e[2]:Destroy() es[p]=nil end
end
cn[#cn+1]=P.PlayerRemoving:Connect(rm)
local gh=N("Highlight",fo,{FillColor=cl.G,OutlineColor=cl.G,FillTransparency=.4,DepthMode=Enum.HighlightDepthMode.AlwaysOnTop})
local gb=N("BillboardGui",fo,{Size=UDim2.new(0,120,0,30),AlwaysOnTop=true})
local gt=N("TextLabel",gb,{Size=UDim2.new(1,0,1,0),BackgroundTransparency=1,Font=Enum.Font.GothamBold,TextSize=13,TextColor3=cl.G,TextStrokeTransparency=0,Text="ARMA"})

local t1,t2=0,0
cn[#cn+1]=R.Heartbeat:Connect(function(dt)
	t1=t1+dt t2=t2+dt
	local mc=LP.Character
	local mh=mc and mc:FindFirstChild("HumanoidRootPart")
	if t1>=0.1 then
		t1=0
		S.mtg=sm()
		for _,p in ipairs(P:GetPlayers()) do
			if p~=LP then
				local c=p.Character
				local hr=c and c:FindFirstChild("HumanoidRootPart")
				local hm=c and c:FindFirstChildOfClass("Humanoid")
				if hr and hm and hm.Health>0 and mh then
					local r=rl(p)
					local d=(hr.Position-mh.Position).Magnitude
					local sh=S.on and S.fl[r] and d<=S.fv
					local e=es[p] or mk()
					es[p]=e
					e[1].Adornee=sh and c or nil
					e[1].Enabled=sh
					e[1].FillColor=cl[r] e[1].OutlineColor=cl[r]
					e[2].Adornee=sh and hr or nil
					e[2].Enabled=sh
					e[3].TextColor3=cl[r]
					e[3].Text=p.DisplayName.." ["..nm[r].."] "..math.floor(d).."m"
				else
					rm(p)
				end
			end
		end
	end
	if t2>=0.5 then
		t2=0
		local g=WS:FindFirstChild("GunDrop",true)
		if S.on and g then
			gh.Adornee=g gh.Enabled=true
			gb.Adornee=g gb.Enabled=true
			if mh and g:IsA("BasePart") then
				gt.Text="ARMA "..math.floor((g.Position-mh.Position).Magnitude).."m"
			end
		else
			gh.Adornee=nil gh.Enabled=false
			gb.Adornee=nil gb.Enabled=false
		end
	end
end)

local rp=RaycastParams.new()
rp.FilterType=Enum.RaycastFilterType.Exclude
local function ac()
	local cm=WS.CurrentCamera
	local mc=LP.Character
	local mh=mc and mc:FindFirstChild("HumanoidRootPart")
	if not (cm and mh) then return end
	local vs=cm.ViewportSize
	local ct=Vector2.new(vs.X/2,vs.Y/2)
	local bp,bd=nil,S.af
	for _,p in ipairs(P:GetPlayers()) do
		local c=p~=LP and p.Character
		local hd=c and (c:FindFirstChild(S.ap) or c:FindFirstChild("Head"))
		local hm=c and c:FindFirstChildOfClass("Humanoid")
		if hd and hm and hm.Health>0 then
			local r=rl(p)
			if (S.at=="T" or S.at==r) and (hd.Position-mh.Position).Magnitude<=S.ad then
				local sp,vis=cm:WorldToViewportPoint(hd.Position)
				if vis then
					local d=(Vector2.new(sp.X,sp.Y)-ct).Magnitude
					if d<bd then
						local ok=true
						if S.aw then
							rp.FilterDescendantsInstances={mc,c}
							ok=not WS:Raycast(cm.CFrame.Position,hd.Position-cm.CFrame.Position,rp)
						end
						if ok then bd=d bp=hd end
					end
				end
			end
		end
	end
	return bp
end
R:BindToRenderStep("ALmm2",Enum.RenderPriority.Camera.Value+1,function()
	fc.Visible=S.sf
	local cm=WS.CurrentCamera
	if S.cz and cm then cm.FieldOfView=S.cv end
	if not S.al then return end
	local tg=ac()
	if cm and tg then
		cm.CFrame=cm.CFrame:Lerp(CFrame.new(cm.CFrame.Position,tg.Position),S.sv)
	end
end)
S.p1=true
print("[ESP] parte 1 ok")local E=getgenv and getgenv() or _G
local S=E.MM2
if not (S and S.p1) then print("[ESP] rode a parte 1 primeiro") return end
local P,R,U=game:GetService("Players"),game:GetService("RunService"),game:GetService("UserInputService")
local VU,TS,Lg=game:GetService("VirtualUser"),game:GetService("TeleportService"),game:GetService("Lighting")
local LP,WS=P.LocalPlayer,workspace
local cn,N,rl=S.cn,S.N,S.rl
local fbv
local function hum()
	local c=LP.Character
	return c and c:FindFirstChildOfClass("Humanoid")
end
S.hum=hum
local lo={B=Lg.Brightness,C=Lg.ClockTime,F=Lg.FogEnd,G=Lg.GlobalShadows,A=Lg.Ambient}
local function fbx(v)
	if v then
		Lg.Brightness=2 Lg.ClockTime=14 Lg.FogEnd=1e5
		Lg.GlobalShadows=false Lg.Ambient=Color3.new(1,1,1)
	else
		Lg.Brightness=lo.B Lg.ClockTime=lo.C Lg.FogEnd=lo.F
		Lg.GlobalShadows=lo.G Lg.Ambient=lo.A
	end
end
S.fbx=fbx
local function fyo()
	if fbv then fbv:Destroy() fbv=nil end
	local h=hum()
	if h then h.PlatformStand=false end
end
S.fyo=fyo

local t2=0
cn[#cn+1]=R.Heartbeat:Connect(function(dt)
	local mc=LP.Character
	local mh=mc and mc:FindFirstChild("HumanoidRootPart")
	local mm=mc and mc:FindFirstChildOfClass("Humanoid")
	if mm then
		if S.wk then mm.WalkSpeed=S.wv end
		if S.jp then mm.UseJumpPower=true mm.JumpPower=S.jv end
	end
	if S.fy and mm and mh then
		if not (fbv and fbv.Parent) then
			fbv=N("BodyVelocity",mh,{MaxForce=Vector3.new(1e5,1e5,1e5),Velocity=Vector3.zero})
			mm.PlatformStand=true
		end
		local cm=WS.CurrentCamera
		local md=mm.MoveDirection
		local v=Vector3.zero
		if cm and md.Magnitude>0 then
			local cf=cm.CFrame
			local lk=cf.LookVector
			local fw=Vector3.new(lk.X,0,lk.Z)
			local rt=Vector3.new(cf.RightVector.X,0,cf.RightVector.Z)
			if fw.Magnitude>0 and rt.Magnitude>0 then
				v=(lk*md:Dot(fw.Unit)+rt.Unit*md:Dot(rt.Unit))*S.fsp
			end
		end
		fbv.Velocity=v
	end
	t2=t2+dt
	if t2>=0.5 then
		t2=0
		if S.fb then fbx(true) end
	end
end)
cn[#cn+1]=R.Stepped:Connect(function()
	local c=LP.Character
	if S.nq and c then
		for _,p in ipairs(c:GetDescendants()) do
			if p:IsA("BasePart") then p.CanCollide=false end
		end
	end
end)
cn[#cn+1]=U.JumpRequest:Connect(function()
	if S.ij then
		local h=hum()
		if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end)
cn[#cn+1]=LP.Idled:Connect(function()
	if S.aa then VU:CaptureController() VU:ClickButton2(Vector2.new()) end
end)
cn[#cn+1]=game:GetService("GuiService").ErrorMessageChanged:Connect(function()
	if S.ar then TS:Teleport(game.PlaceId,LP) end
end)

-- silent aim (dentro do hook so propriedades, nada de metodo)
local function fx(s,m,...)
	if not S.sa or not S.mtg or typeof(s)~="Instance" then return end
	if checkcaller and checkcaller() then return end
	local p=s.Parent
	local g=false
	while p and p~=game do
		if p.Name=="Gun" then g=true break end
		p=p.Parent
	end
	if not g or not S.mtg.Parent then return end
	local tp=S.mtg.Position
	local a=({...})
	local n=select("#",...)
	if S.db then
		local ty={}
		for i=1,n do ty[i]=typeof(a[i]) end
		print("[ESP] "..s.Name.." "..m.." ("..table.concat(ty,", ")..")")
	end
	for i=1,n do
		local v=a[i]
		if typeof(v)=="Vector3" then a[i]=tp return a,n
		elseif typeof(v)=="CFrame" then a[i]=CFrame.new(tp) return a,n end
	end
end
local nc=newcclosure or function(f) return f end
local bx={}
local hd=nc(function(s,...)
	local m=getnamecallmethod()
	if m=="InvokeServer" or m=="FireServer" then
		local a,n=fx(s,m,...)
		if a then return bx.o(s,unpack(a,1,n)) end
	end
	return bx.o(s,...)
end)
local hi
if hookmetamethod and getnamecallmethod then
	bx.o=hookmetamethod(game,"__namecall",hd)
	hi="hookmetamethod"
elseif getrawmetatable and setreadonly and getnamecallmethod then
	local mt=getrawmetatable(game)
	setreadonly(mt,false)
	bx.o=mt.__namecall
	mt.__namecall=hd
	setreadonly(mt,true)
	hi="rawmetatable"
elseif hookfunction then
	local function hf(o,m)
		local old
		old=hookfunction(o,nc(function(s,...)
			local a,n=fx(s,m,...)
			if a then return old(s,unpack(a,1,n)) end
			return old(s,...)
		end))
	end
	hf(Instance.new("RemoteEvent").FireServer,"FireServer")
	hf(Instance.new("RemoteFunction").InvokeServer,"InvokeServer")
	hi="hookfunction"
end
print(hi and ("[ESP] silent aim via "..hi) or "[ESP] executor sem hook, silent aim indisponivel")

local function gg()
	local mc=LP.Character
	local hr=mc and mc:FindFirstChild("HumanoidRootPart")
	local g=WS:FindFirstChild("GunDrop",true)
	if not (hr and g) then return end
	local pt=g:IsA("BasePart") and g or g:FindFirstChildWhichIsA("BasePart")
	if not pt then return end
	local back=hr.CFrame
	hr.CFrame=pt.CFrame
	if firetouchinterest then
		pcall(function() firetouchinterest(hr,pt,0) firetouchinterest(hr,pt,1) end)
	end
	task.wait(0.25)
	hr.CFrame=back
end
S.gg=gg
task.spawn(function()
	while S.alive do
		if S.ag and rl(LP)=="I" then gg() end
		task.wait(0.6)
	end
end)
S.tpr=function(r)
	local c=LP.Character
	local h=c and c:FindFirstChild("HumanoidRootPart")
	if not h then return end
	for _,p in ipairs(P:GetPlayers()) do
		if p~=LP and rl(p)==r then
			local t=p.Character and p.Character:FindFirstChild("HumanoidRootPart")
			if t then h.CFrame=t.CFrame*CFrame.new(0,0,4) return end
		end
	end
end
S.kl=function()
	for _,k in ipairs({"on","al","sa","wk","jp","nq","ij","fy","ag","aa","ar","cz","fb"}) do S[k]=false end
	S.alive=false
	local h=hum()
	if h then h.WalkSpeed=16 h.JumpPower=50 end
	fyo() fbx(false)
	pcall(function() R:UnbindFromRenderStep("ALmm2") end)
	for _,x in ipairs(cn) do pcall(function() x:Disconnect() end) end
	pcall(function() S.sg:Destroy() end)
end
S.p2=true
print("[ESP] parte 2 ok")local E=getgenv and getgenv() or _G
local S=E.MM2
if not (S and S.p2) then print("[ESP] rode as partes 1 e 2 primeiro") return end
local U=game:GetService("UserInputService")
local TS=game:GetService("TeleportService")
local LP=game:GetService("Players").LocalPlayer
local cn,N,sg=S.cn,S.N,S.sg
local mp={Assassino="M",Xerife="S",Todos="T"}
local BT,TBc,WH=Color3.fromRGB(40,40,50),Color3.fromRGB(45,45,60),Color3.new(1,1,1)
local GRN,RED,SEL=Color3.fromRGB(35,110,60),Color3.fromRGB(110,40,40),Color3.fromRGB(60,100,200)
local lc=0
local function lo()
	lc=lc+1
	return lc
end
local function dg(h,f,tap)
	local d,s,o
	h.InputBegan:Connect(function(i)
		if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
			d,s,o=true,i.Position,f.Position
			i.Changed:Connect(function()
				if i.UserInputState==Enum.UserInputState.End then
					d=false
					if tap and (i.Position-s).Magnitude<8 then tap() end
				end
			end)
		end
	end)
	cn[#cn+1]=U.InputChanged:Connect(function(i)
		if d and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement) then
			local e=i.Position-s
			f.Position=UDim2.new(o.X.Scale,o.X.Offset+e.X,o.Y.Scale,o.Y.Offset+e.Y)
		end
	end)
end
local W=N("Frame",sg,{Size=UDim2.new(0,380,0,250),Position=UDim2.new(.5,-190,.5,-125),BackgroundColor3=Color3.fromRGB(25,25,32),BorderSizePixel=0})
N("UICorner",W)
local US=N("UIScale",W,{Scale=1})
local tb=N("Frame",W,{Size=UDim2.new(1,0,0,28),BackgroundColor3=TBc,BorderSizePixel=0})
N("UICorner",tb)
local ti=N("TextLabel",tb,{Size=UDim2.new(1,-40,1,0),Position=UDim2.new(0,10,0,0),BackgroundTransparency=1,Text="ESP MM2 (carregando...)",TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left})
local cx=N("TextButton",tb,{Size=UDim2.new(0,26,0,20),Position=UDim2.new(1,-30,0,4),BackgroundColor3=Color3.fromRGB(200,60,60),Text="X",TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=13})
N("UICorner",cx)
local ob=N("TextButton",sg,{Size=UDim2.new(0,44,0,44),Position=UDim2.new(0,10,0.4,0),BackgroundColor3=TBc,Text="ESP",TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=12})
N("UICorner",ob,{CornerRadius=UDim.new(1,0)})
dg(tb,W)
dg(ob,ob,function() W.Visible=not W.Visible end)
cx.Activated:Connect(function() W.Visible=false end)

local sb=N("ScrollingFrame",W,{Position=UDim2.new(0,5,0,32),Size=UDim2.new(0,80,1,-37),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=0,CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y})
N("UIListLayout",sb,{Padding=UDim.new(0,3),SortOrder=Enum.SortOrder.LayoutOrder})
local pages,tbs,first={},{}
local function show(n)
	for k,v in pairs(pages) do
		v.Visible=(k==n)
		tbs[k].BackgroundColor3=(k==n) and SEL or TBc
	end
end
local function tab(n)
	local b=N("TextButton",sb,{Size=UDim2.new(1,0,0,28),BackgroundColor3=TBc,Text=n,TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=12,LayoutOrder=lo()})
	N("UICorner",b)
	local pg=N("ScrollingFrame",W,{Position=UDim2.new(0,90,0,32),Size=UDim2.new(1,-95,1,-37),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,CanvasSize=UDim2.new(0,0,0,0),AutomaticCanvasSize=Enum.AutomaticSize.Y,Visible=false})
	N("UIListLayout",pg,{Padding=UDim.new(0,4),SortOrder=Enum.SortOrder.LayoutOrder})
	pages[n]=pg tbs[n]=b
	b.Activated:Connect(function() show(n) end)
	if not first then first=n show(n) end
	return pg
end
local function mb(pg,h)
	local b=N("TextButton",pg,{Size=UDim2.new(1,-8,0,h),BackgroundColor3=BT,TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=12,LayoutOrder=lo()})
	N("UICorner",b)
	return b
end
local function tg(pg,n,d,cb)
	local b=mb(pg,30)
	local v=d
	local function up()
		b.Text=n..": "..(v and "ON" or "OFF")
		b.BackgroundColor3=v and GRN or RED
	end
	b.Activated:Connect(function() v=not v up() cb(v) end)
	up()
end
local function bn(pg,n,cb)
	local b=mb(pg,30)
	b.Text=n b.BackgroundColor3=Color3.fromRGB(50,70,120)
	b.Activated:Connect(function() cb() end)
end
local function dd(pg,n,o,d,cb)
	local b=mb(pg,30)
	local i=1
	for k,v in ipairs(o) do if v==d then i=k end end
	local function up() b.Text=n..": "..o[i] end
	b.Activated:Connect(function() i=i%#o+1 up() cb(o[i]) end)
	up()
end
-- sl(pagina, nome, minimo, maximo, passo, PADRAO, sufixo, funcao)
local function sl(pg,n,mn,mx,inc,d,su,cb)
	local f=N("Frame",pg,{Size=UDim2.new(1,-8,0,46),BackgroundColor3=BT,LayoutOrder=lo()})
	N("UICorner",f)
	local lb=N("TextLabel",f,{Size=UDim2.new(1,-16,0,20),Position=UDim2.new(0,8,0,2),BackgroundTransparency=1,TextColor3=WH,Font=Enum.Font.GothamBold,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,Text=n})
	local br=N("TextButton",f,{Size=UDim2.new(1,-20,0,22),Position=UDim2.new(0,10,0,22),BackgroundTransparency=1,Text=""})
	local tr=N("Frame",br,{Size=UDim2.new(1,0,0,8),Position=UDim2.new(0,0,.5,-4),BackgroundColor3=Color3.fromRGB(70,70,85),BorderSizePixel=0})
	N("UICorner",tr)
	local fi=N("Frame",tr,{BackgroundColor3=Color3.fromRGB(60,140,255),BorderSizePixel=0})
	N("UICorner",fi)
	local function set(x,q)
		x=math.clamp(math.floor((x-mn)/inc+0.5)*inc+mn,mn,mx)
		fi.Size=UDim2.new((x-mn)/(mx-mn),0,1,0)
		lb.Text=n..": "..x..su
		if not q then cb(x) end
	end
	local dr=false
	local function mv(px) set(mn+(mx-mn)*math.clamp((px-br.AbsolutePosition.X)/br.AbsoluteSize.X,0,1)) end
	br.InputBegan:Connect(function(i)
		if i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1 then
			dr=true pg.ScrollingEnabled=false
			mv(i.Position.X)
		end
	end)
	cn[#cn+1]=U.InputChanged:Connect(function(i)
		if dr and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseMovement) then mv(i.Position.X) end
	end)
	cn[#cn+1]=U.InputEnded:Connect(function(i)
		if dr and (i.UserInputType==Enum.UserInputType.Touch or i.UserInputType==Enum.UserInputType.MouseButton1) then
			dr=false pg.ScrollingEnabled=true
		end
	end)
	set(d,true)
end
local function safe(f)
	return function(...)
		local ok,e=pcall(f,...)
		if not ok then
			ti.Text="erro: "..tostring(e):sub(1,70)
			print("[ESP] "..tostring(e))
		end
	end
end
tg,bn,dd,sl=safe(tg),safe(bn),safe(dd),safe(sl)

local t=tab("ESP")
tg(t,"ESP",true,function(v) S.on=v end)
tg(t,"Xerife",true,function(v) S.fl.S=v end)
tg(t,"Assassino",true,function(v) S.fl.M=v end)
tg(t,"Inocente",true,function(v) S.fl.I=v end)
sl(t,"Distancia ESP",80,420,5,250," studs",function(v) S.fv=v end)

local a=tab("Aim")
tg(a,"Aimlock",false,function(v) S.al=v end)
dd(a,"Alvo",{"Assassino","Xerife","Todos"},"Assassino",function(o) S.at=mp[o] or "M" end)
dd(a,"Parte",{"Head","HumanoidRootPart"},"Head",function(o) S.ap=o end)
sl(a,"Distancia do aimlock",50,600,10,300," studs",function(v) S.ad=v end)
sl(a,"Tamanho do FOV",50,400,5,150," px",function(v) S.af=v S.fc.Size=UDim2.new(0,v*2,0,v*2) end)
tg(a,"Mostrar FOV",true,function(v) S.sf=v end)
sl(a,"Suavidade (1 lento, 10 rapido)",1,10,1,6,"",function(v) S.sv=v/10 end)
tg(a,"Checar parede (aimlock)",true,function(v) S.aw=v end)
tg(a,"Silent Aim (assassino)",false,function(v) S.sa=v end)
tg(a,"Debug do silent aim",false,function(v) S.db=v end)

local p=tab("Player")
tg(p,"Velocidade",false,function(v)
	S.wk=v
	local h=S.hum()
	if h and not v then h.WalkSpeed=16 end
end)
sl(p,"Valor da velocidade",16,150,2,32,"",function(v) S.wv=v end)
tg(p,"Pulo alto",false,function(v)
	S.jp=v
	local h=S.hum()
	if h and not v then h.JumpPower=50 end
end)
sl(p,"Valor do pulo",50,200,5,70,"",function(v) S.jv=v end)
tg(p,"Pulo infinito",false,function(v) S.ij=v end)
tg(p,"Noclip",false,function(v) S.nq=v end)
tg(p,"Voar",false,function(v) S.fy=v if not v then S.fyo() end end)
sl(p,"Velocidade do voo",20,150,5,60,"",function(v) S.fsp=v end)

local au=tab("Auto")
tg(au,"Anti AFK",false,function(v) S.aa=v end)
tg(au,"Pegar arma automatico",false,function(v) S.ag=v end)
tg(au,"Reentrar se desconectar",false,function(v) S.ar=v end)

local tp=tab("TP")
bn(tp,"Pegar arma (vai e volta)",function() task.spawn(S.gg) end)
bn(tp,"TP no Xerife",function() S.tpr("S") end)
bn(tp,"TP no Assassino",function() S.tpr("M") end)

local m=tab("Misc")
tg(m,"Fullbright",false,function(v) S.fb=v S.fbx(v) end)
tg(m,"FOV da camera",false,function(v) S.cz=v end)
sl(m,"Valor do FOV da camera",70,120,1,90,"",function(v) S.cv=v end)
bn(m,"Resetar personagem",function()
	local h=S.hum()
	if h then h.Health=0 end
end)
bn(m,"Reentrar no servidor",function() TS:Teleport(game.PlaceId,LP) end)

local c=tab("Config")
sl(c,"Tamanho da GUI",60,130,5,100,"%",function(v) US.Scale=v/100 end)
sl(c,"Transparencia da GUI",0,60,5,0,"%",function(v) W.BackgroundTransparency=v/100 end)
dd(c,"Cor do FOV",{"Branco","Vermelho","Verde","Azul"},"Branco",function(o)
	S.fs.Color=({Branco=Color3.new(1,1,1),Vermelho=Color3.fromRGB(255,60,60),Verde=Color3.fromRGB(60,255,100),Azul=Color3.fromRGB(60,140,255)})[o]
end)
bn(c,"Fechar script",function() S.kl() end)

if not ti.Text:find("erro") then ti.Text="ESP MM2" end
print("[ESP] menu pronto")
