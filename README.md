-- Quatro em linha 1.1 | LocalScript em StarterPlayerScripts para abrir o painel.
-- Como ModuleScript, use require(game.ReplicatedStorage.Connect4AI).Panel() no cliente.
-- As colunas vão de 1 a 7. A linha 1 é o topo. X = 1, O = -1.
local AI = {}
local order = {4,3,5,2,6,1,7}
local lines = {}
local function inside(r,c)
    return r>=1 and r<=6 and c>=1 and c<=7
end

-- Pré-calcula os 69 grupos possíveis de quatro casas.
for r=1,6 do
    for c=1,7 do
        for _,dir in ipairs({{0,1},{1,0},{1,1},{1,-1}}) do
            local dr,dc = dir[1],dir[2]
            if inside(r+3*dr,c+3*dc) then
                local group = {}
                for i=0,3 do
                    group[i+1]=(r+i*dr-1)*7+c+i*dc
                end
                table.insert(lines,group)
            end
        end
    end
end

function AI.NewBoard()
    local b={}
    for r=1,6 do b[r]={0,0,0,0,0,0,0} end
    return b
end

local function unpackBoard(b)
    local a,h={},{}
    for c=1,7 do
        local gap=false
        h[c]=0
        for r=6,1,-1 do
            local x=b[r][c]
            assert(x==0 or x==1 or x==-1,"Casa inválida")
            local i=(r-1)*7+c
            a[i]=x
            if x==0 then
                if not gap then h[c]=i end
                gap=true
            else
                assert(not gap,"Peça sem apoio")
            end
        end
    end
    return a,h
end

local function winner(a)
    for _,g in ipairs(lines) do
        local v=a[g[1]]
        if v~=0 and v==a[g[2]] and v==a[g[3]] and v==a[g[4]] then
            return v
        end
    end
    return 0
end

function AI.IsWinningMove(b,p)
    assert(p==1 or p==-1)
    local a=unpackBoard(b)
    return winner(a)==p
end

-- Altera apenas a posição escolhida. Retorna a linha ou nil.
function AI.Drop(b,c,p)
    assert(p==1 or p==-1)
    local a,h=unpackBoard(b)
    if not h[c] or h[c]<=0 or winner(a)~=0 then return nil end
    local row=math.ceil(h[c]/7)
    b[row][c]=p
    return row
end

local weights={[0]=0,1,7,45,100000}
local function evaluate(a,p)
    local score=0
    for i=4,42,7 do score=score+3*p*a[i] end
    for _,g in ipairs(lines) do
        local positive,negative=0,0
        for j=1,4 do
            local x=a[g[j]]*p
            if x==1 then positive=positive+1
            elseif x==-1 then negative=negative+1 end
        end
        if negative==0 then score=score+weights[positive]
        elseif positive==0 then score=score-weights[negative] end
    end
    return score
end

-- Minimax na forma negamax com poda alfa-beta. A busca usa uma cópia.
local function search(a,h,p,d,alpha,beta)
    if winner(a)~=0 then return -100000-d,nil end
    local best,col=-math.huge,nil
    for _,c in ipairs(order) do
        local i=h[c]
        if i>0 then
            if d==0 then return evaluate(a,p),nil end
            a[i],h[c]=p,i-7
            local score=-search(a,h,-p,d-1,-beta,-alpha)
            a[i],h[c]=0,i
            if score>best then best,col=score,c end
            alpha=math.max(alpha,best)
            if alpha>=beta then break end
        end
    end
    if not col then return 0,nil end
    return best,col
end

-- Retorna coluna e avaliação. Coluna nil significa partida encerrada.
function AI.GetBestMove(b,p,depth)
    assert(p==1 or p==-1)
    depth=depth or 5
    assert(depth>=1 and depth<=7 and depth%1==0,"Use profundidade inteira de 1 a 7")
    local a,h=unpackBoard(b)
    local win=winner(a)
    if win~=0 then return nil,win*p*100000 end
    local score,c=search(a,h,p,depth,-math.huge,math.huge)
    return c,score
end

function AI.Render(b)
    local rows={"1 2 3 4 5 6 7"}
    local symbols={[-1]="O",[0]=".",[1]="X"}
    for r=1,6 do
        local row={}
        for c=1,7 do row[c]=symbols[b[r][c]] end
        table.insert(rows,table.concat(row," "))
    end
    return table.concat(rows,"\n")
end

-- Partida local automática entre duas IAs. Retorna resultado e tabuleiro.
function AI.Demo(depth)
    local b,p=AI.NewBoard(),1
    for turn=1,42 do
        local c=AI.GetBestMove(b,p,depth or 4)
        assert(AI.Drop(b,c,p))
        local name=p==1 and "X" or "O"
        print(turn.." • "..name.." na coluna "..c.."\n"..AI.Render(b))
        if AI.IsWinningMove(b,p) then
            print(name.." venceu!")
            return p,b
        end
        p=-p
        if task then task.wait(0.35) end
    end
    print("Empate!")
    return 0,b
end
-- Controle da simulação local. Pausar preserva a vez e as peças.
function AI.Session()
    local s={board=AI.NewBoard(),piece=1,count=0,on=false}
    function s:toggle()
        if self.result then
            self.board,self.piece,self.count,self.result=AI.NewBoard(),1,0,nil
        end
        self.on=not self.on
    end
    function s:step()
        if not self.on then return end
        local c=AI.GetBestMove(self.board,self.piece,4)
        assert(AI.Drop(self.board,c,self.piece))
        self.count=self.count+1
        if AI.IsWinningMove(self.board,self.piece) then
            self.result=self.piece==1 and "Coral venceu" or "Azul venceu"
        elseif self.count==42 then self.result="Empate" end
        self.on=self.result==nil
        self.piece=-self.piece
    end
    return s
end

function AI.Panel()
    local player=game:GetService("Players").LocalPlayer
    local root=player:WaitForChild("PlayerGui")
    local input=game:GetService("UserInputService")
    local old=root:FindFirstChild("QuatroLocal")
    if old then old:Destroy() end
    local gui=Instance.new("ScreenGui")
    gui.Name="QuatroLocal"
    gui.ResetOnSpawn=false
    gui.Parent=root
    local rgb,px=Color3.fromRGB,UDim2.fromOffset
    local dark,purple=rgb(20,18,30),rgb(73,49,117)
    local function box(parent,kind,x,y,w,h,color,label)
        local v=Instance.new(kind)
        v.Position,v.Size=px(x,y),px(w,h)
        v.BackgroundColor3,v.BorderSizePixel=color,0
        if label then
            v.Text,v.TextColor3,v.TextSize,v.Font=label,rgb(249,246,255),15,Enum.Font.GothamBold
        end
        Instance.new("UICorner",v).CornerRadius=UDim.new(0,10)
        v.Parent=parent
        return v
    end
    local panel=box(gui,"Frame",12,12,244,292,dark)
    local header=box(panel,"TextLabel",0,0,198,44,dark,"ETFB   /   Quatro em linha")
    header.Active=true
    local mini=box(panel,"TextButton",200,3,40,38,purple,"−")
    local body=box(panel,"Frame",0,44,244,248,dark)
    local status=box(body,"TextLabel",8,0,228,26,dark,"")
    local toggle=box(body,"TextButton",12,200,220,42,purple,"")
    local colors={[0]=rgb(48,43,67),[1]=rgb(255,116,110),[-1]=rgb(86,195,255)}
    local cells={}
    for i=0,41 do
        cells[i+1]=box(body,"Frame",20+i%7*30,30+math.floor(i/7)*28,22,22,colors[0])
        cells[i+1].UICorner.CornerRadius=UDim.new(1,0)
    end
    local s=AI.Session()
    local function draw()
        for i,v in ipairs(cells) do
            v.BackgroundColor3=colors[s.board[math.ceil(i/7)][(i-1)%7+1]]
        end
        status.Text=s.result or ((s.on and "Jogando" or "Pausado").."  •  "..s.count.."/42")
        toggle.Text=s.result and "Nova partida" or (s.on and "ON   •   Pausar" or "OFF   •   Ativar")
        toggle.BackgroundColor3=s.on and rgb(16,109,85) or purple
    end
    local drag,start,origin
    local function move(x,y)
        local bounds=gui.AbsoluteSize-panel.AbsoluteSize
        panel.Position=px(math.max(0,math.min(x,bounds.X)),math.max(0,math.min(y,bounds.Y)))
    end
    local function fit()
        move(panel.Position.X.Offset,panel.Position.Y.Offset)
    end
    gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(fit)
    panel:GetPropertyChangedSignal("AbsoluteSize"):Connect(fit)
    header.InputBegan:Connect(function(e)
        if e.UserInputType==Enum.UserInputType.Touch or e.UserInputType==Enum.UserInputType.MouseButton1 then
            drag,start,origin=e,e.Position,panel.Position
        end
    end)
    local changed=input.InputChanged:Connect(function(e)
        if drag and (e==drag or (drag.UserInputType==Enum.UserInputType.MouseButton1 and e.UserInputType==Enum.UserInputType.MouseMovement)) then
            local d=e.Position-start
            move(origin.X.Offset+d.X,origin.Y.Offset+d.Y)
        end
    end)
    local ended=input.InputEnded:Connect(function(e)
        if e==drag or e.UserInputType==Enum.UserInputType.MouseButton1 then drag=nil end
    end)
    gui.Destroying:Connect(function()
        changed:Disconnect()
        ended:Disconnect()
    end)
    mini.Activated:Connect(function()
        body.Visible=not body.Visible
        panel.Size=px(244,body.Visible and 292 or 44)
        mini.Text=body.Visible and "−" or "+"
    end)
    toggle.Activated:Connect(function()
        s:toggle()
        draw()
    end)
    draw()
    task.spawn(function()
        while gui.Parent do
            task.wait(0.55)
            if gui.Parent and s.on then
                s:step()
                draw()
            end
        end
    end)
    return gui
end

if script and script:IsA("LocalScript") then AI.Panel() end
return AI
