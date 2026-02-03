# Guia de Otimização para Scripts Lua

## Índice

1. [Cache de Funções Nativas](#1-cache-de-funções-nativas)
2. [Cache de Hash Keys](#2-cache-de-hash-keys)
3. [Cache de GamePool](#3-cache-de-gamepool)
4. [Sleep Dinâmico](#4-sleep-dinâmico)
5. [Loops Otimizados](#5-loops-otimizados)
6. [Variáveis Locais](#6-variáveis-locais)
7. [Consolidação de Threads](#7-consolidação-de-threads)
8. [Intervalos Inteligentes](#8-intervalos-inteligentes)
9. [Early Returns e Breaks](#9-early-returns-e-breaks)
10. [Pré-computação de Dados](#10-pré-computação-de-dados)
11. [Boas Práticas Gerais](#11-boas-práticas-gerais)

---

## 1. Cache de Funções Nativas

### O Problema

Chamar funções nativas diretamente em loops causa overhead de busca repetida no escopo global.

### Exemplo Incorreto

```lua
CreateThread(function()
    while true do
        local ped = PlayerPedId()
        local coords = GetEntityCoords(ped)
        Wait(0)
    end
end)
```

### Exemplo Otimizado

```lua
local PlayerPedId = PlayerPedId
local GetEntityCoords = GetEntityCoords

CreateThread(function()
    while true do
        local ped = PlayerPedId()
        local coords = GetEntityCoords(ped)
        Wait(0)
    end
end)
```

### Explicação

Lua busca variáveis primeiro no escopo local e depois no global. Armazenar funções nativas como variáveis locais elimina a busca global repetida, economizando microsegundos que se acumulam em loops.

---

## 2. Cache de Hash Keys

### O Problema

A função `GetHashKey()` é custosa quando chamada repetidamente para os mesmos valores.

### Exemplo Incorreto

```lua
CreateThread(function()
    while true do
        local model = GetHashKey('prop_boombox_01')
        if GetEntityModel(entity) == model then
            -- fazer algo
        end
        Wait(100)
    end
end)
```

### Exemplo Otimizado

```lua
local BOOMBOX_HASH = GetHashKey('prop_boombox_01')

CreateThread(function()
    while true do
        if GetEntityModel(entity) == BOOMBOX_HASH then
            -- fazer algo
        end
        Wait(100)
    end
end)
```

### Explicação

O hash de um modelo nunca muda durante a execução do script. Calcule uma vez no início e reutilize a variável.

---

## 3. Cache de GamePool

### O Problema

`GetGamePool('CObject')` retorna todos os objetos do mundo a cada chamada, podendo incluir milhares de entidades.

### Exemplo Incorreto

```lua
function FindNearbyBoombox()
    local objects = GetGamePool('CObject')  -- Pode ter 5000+ objetos
    for _, obj in ipairs(objects) do
        -- verificar cada um
    end
end

CreateThread(function()
    while true do
        FindNearbyBoombox()
        Wait(0)
    end
end)
```

### Exemplo Otimizado

```lua
local cachedObjects = {}
local cacheTime = 0
local CACHE_DURATION = 500  -- 500ms

function GetCachedObjects()
    local now = GetGameTimer()
    if now - cacheTime > CACHE_DURATION then
        cachedObjects = GetGamePool('CObject')
        cacheTime = now
    end
    return cachedObjects
end
```

### Explicação

O GamePool é atualizado apenas quando necessário (neste exemplo, a cada 500ms). Múltiplas chamadas dentro do intervalo reutilizam o cache, reduzindo chamadas de 60 por segundo para apenas 2 por segundo.

---

## 4. Sleep Dinâmico

### O Problema

`Wait(0)` executa a cada frame (aproximadamente 16ms em 60fps), consumindo CPU constantemente.

### Exemplo Incorreto

```lua
CreateThread(function()
    while true do
        local sleep = 1000
        
        if isHoldingBoombox then
            sleep = 0  -- Executa 60 vezes por segundo
        end
        
        Wait(sleep)
    end
end)
```

### Exemplo Otimizado

```lua
CreateThread(function()
    while true do
        local sleep = 1000  -- Idle: verifica 1x por segundo
        
        if isHoldingBoombox then
            sleep = 50  -- Ativo: 20x por segundo
        elseif isNearBoombox then
            sleep = 100  -- Próximo: 10x por segundo
        end
        
        Wait(sleep)
    end
end)
```

### Regras de Sleep

- Nunca use `Wait(0)` em loops de produção
- Mínimo recomendado: `Wait(50)` para interações
- Estado idle: `Wait(500)` a `Wait(1000)`
- Verificações periódicas: `Wait(5000)` a `Wait(15000)`

---

## 5. Loops Otimizados

### O Problema

A função `ipairs()` cria iteradores, enquanto o operador `#` é mais rápido para arrays numéricos.

### Exemplo Mais Lento

```lua
for _, item in ipairs(myTable) do
    -- processar
end
```

### Exemplo Mais Rápido

```lua
for i = 1, #myTable do
    local item = myTable[i]
    -- processar
end
```

### Dicas

- Use arrays numéricos quando a ordem importa
- Use o operador `#` para contagem
- Evite `pairs()` em loops muito frequentes
- Use `pairs()` apenas para tabelas não-sequenciais

---

## 6. Variáveis Locais

### O Problema

Acessar variáveis globais é mais lento que acessar variáveis locais.

### Exemplo Incorreto

```lua
function ProcessBoombox()
    local coords = GetEntityCoords(PlayerPedId())
    -- coords recriado a cada chamada
end
```

### Exemplo Otimizado

```lua
local playerCoords = vector3(0, 0, 0)

function UpdatePlayerCoords()
    playerCoords = GetEntityCoords(PlayerPedId())
end

function ProcessBoombox()
    -- usa playerCoords cacheado
end
```

### Hierarquia de Velocidade

Do mais rápido para o mais lento:

1. Variáveis locais da função
2. Variáveis locais do arquivo (upvalues)
3. Variáveis globais
4. Índices de tabela

---

## 7. Consolidação de Threads

### O Problema

Múltiplos `CreateThread` criam overhead de agendamento do sistema.

### Exemplo Incorreto

```lua
CreateThread(function()
    while true do
        CheckBoomboxDistance()
        Wait(100)
    end
end)

CreateThread(function()
    while true do
        UpdateBoomboxVolume()
        Wait(100)
    end
end)

CreateThread(function()
    while true do
        CheckBoomboxInteraction()
        Wait(100)
    end
end)
```

### Exemplo Otimizado

```lua
CreateThread(function()
    while true do
        CheckBoomboxDistance()
        UpdateBoomboxVolume()
        CheckBoomboxInteraction()
        Wait(100)
    end
end)
```

### Explicação

Menos threads significa menos overhead de troca de contexto. Agrupe operações com intervalos similares. Mantenha threads separadas apenas quando realmente necessário (por exemplo, callbacks de NUI).

---

## 8. Intervalos Inteligentes

### Tabela de Referência

| Operação | Intervalo Recomendado |
|----------|----------------------|
| Renderização de texto 3D | 0ms (necessário) |
| Controles/Input | 0-50ms |
| Interação com objetos | 50-100ms |
| Atualização de posição | 100-200ms |
| Verificação de proximidade | 200-500ms |
| Limpeza de entidades | 5000-15000ms |
| Sincronização com servidor | 1000-5000ms |

### Dica

Pergunte-se: "O jogador vai notar se isso atualizar 50ms mais tarde?" Se a resposta for não, aumente o intervalo.

---

## 9. Early Returns e Breaks

### O Problema

Continuar processando quando já encontrou o resultado desejado.

### Exemplo Incorreto

```lua
function FindMyBoombox()
    local found = nil
    local objects = GetCachedObjects()
    
    for i = 1, #objects do
        local obj = objects[i]
        if GetEntityModel(obj) == BOOMBOX_HASH then
            if NetworkGetEntityOwner(obj) == PlayerId() then
                found = obj
                -- Continua iterando mesmo após encontrar
            end
        end
    end
    
    return found
end
```

### Exemplo Otimizado

```lua
function FindMyBoombox()
    local objects = GetCachedObjects()
    
    for i = 1, #objects do
        local obj = objects[i]
        if GetEntityModel(obj) == BOOMBOX_HASH then
            if NetworkGetEntityOwner(obj) == PlayerId() then
                return obj  -- Para imediatamente
            end
        end
    end
    
    return nil
end
```

### Princípio

- Use `return` assim que tiver o resultado
- Use `break` para sair de loops
- Use `continue` (ou `goto` em Lua) para pular iterações desnecessárias

---

## 10. Pré-computação de Dados

### O Problema

Processar dados estáticos repetidamente em cada iteração.

### Exemplo Incorreto

```lua
CreateThread(function()
    while true do
        for _, zone in pairs(Config.MusicZones) do
            if zone.enabled then  -- Verificado a cada iteração
                -- processar zona
            end
        end
        Wait(100)
    end
end)
```

### Exemplo Otimizado

```lua
-- Pré-computa zonas válidas uma vez
local validZones = {}
for _, zone in pairs(Config.MusicZones) do
    if zone.enabled then
        validZones[#validZones + 1] = zone
    end
end

CreateThread(function()
    while true do
        for i = 1, #validZones do
            local zone = validZones[i]
            -- processar zona (já sabemos que é válida)
        end
        Wait(100)
    end
end)
```

---

## 11. Boas Práticas Gerais

### Evite

- `Wait(0)` em loops de produção
- `GetGamePool()` sem cache
- `GetHashKey()` repetido para os mesmos valores
- Criar tabelas dentro de loops frequentes
- Concatenação de strings em loops (use `table.concat`)
- Funções anônimas repetidas

### Prefira

- Variáveis locais sempre que possível
- Cache de resultados custosos
- Early returns e breaks
- Pré-computação de dados estáticos
- Reutilização de tabelas

### Ferramentas de Debug

- Use `resmon 1` no console F8 para monitorar consumo
- Identifique scripts com mais de 0.5ms como problemáticos
- Use `GetGameTimer()` para medir funções específicas

---

## Exemplo de Profiling

```lua
function ProfiledFunction()
    local startTime = GetGameTimer()
    
    -- Código a ser medido
    HeavyOperation()
    
    local elapsed = GetGameTimer() - startTime
    if elapsed > 5 then  -- Se demorou mais de 5ms
        print(('[PERF] HeavyOperation levou %dms'):format(elapsed))
    end
end
```

---

## Resumo de Impacto

As otimizações aplicadas podem resultar em:

| Técnica | Economia Estimada |
|---------|-------------------|
| Cache de GamePool | aproximadamente 40% |
| Sleep dinâmico | aproximadamente 30% |
| Cache de hash | aproximadamente 10% |
| Consolidação de threads | aproximadamente 10% |
| Outras otimizações | aproximadamente 10% |
