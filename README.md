================================================================================
           GUIA DE OTIMIZAÇÃO PARA SCRIPTS LUA - DNZX
================================================================================
ÍNDICE
================================================================================

1. Cache de Funções Nativas
2. Cache de Hash Keys
3. Cache de GamePool
4. Sleep Dinâmico
5. Loops Otimizados
6. Variáveis Locais
7. Consolidação de Threads
8. Intervalos Inteligentes
9. Early Returns e Breaks
10. Pré-computação de Dados
11. Boas Práticas Gerais

================================================================================
1. CACHE DE FUNÇÕES NATIVAS
================================================================================

PROBLEMA:
  Chamar natives diretamente em loops causa overhead de lookup repetido.

ANTES (ruim):
  CreateThread(function()
      while true do
          local ped = PlayerPedId()
          local coords = GetEntityCoords(ped)
          Wait(0)
      end
  end)

DEPOIS (otimizado):
  local PlayerPedId = PlayerPedId
  local GetEntityCoords = GetEntityCoords
  
  CreateThread(function()
      while true do
          local ped = PlayerPedId()
          local coords = GetEntityCoords(ped)
          Wait(0)
      end
  end)

EXPLICAÇÃO:
  .lua busca variáveis primeiro no escopo local, depois no global.
  Cachear funções nativas como variáveis locais elimina a busca global
  repetida, economizando microsegundos que se acumulam em loops.

================================================================================
2. CACHE DE HASH KEYS
================================================================================

PROBLEMA:
  GetHashKey() é uma operação custosa quando chamada repetidamente.

ANTES (ruim):
  CreateThread(function()
      while true do
          local model = GetHashKey('prop_boombox_01')
          if GetEntityModel(entity) == model then
              -- fazer algo
          end
          Wait(100)
      end
  end)

DEPOIS (otimizado):
  local BOOMBOX_HASH = GetHashKey('prop_boombox_01')
  
  CreateThread(function()
      while true do
          if GetEntityModel(entity) == BOOMBOX_HASH then
              -- fazer algo
          end
          Wait(100)
      end
  end)

EXPLICAÇÃO:
  O hash de um modelo nunca muda durante a execução. Calcule uma vez
  no início do script e reutilize a variável.

================================================================================
3. CACHE DE GAMEPOOL
================================================================================

PROBLEMA:
  GetGamePool('CObject') retorna TODOS os objetos do mundo. Extremamente pesado.

ANTES (ruim):
  function FindNearbyBoombox()
      local objects = GetGamePool('CObject')  -- Pode ter 5000+ objetos!
      for _, obj in ipairs(objects) do
          -- verificar cada um
      end
  end
  
  -- Chamado a cada frame
  CreateThread(function()
      while true do
          FindNearbyBoombox()
          Wait(0)
      end
  end)

DEPOIS (otimizado):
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

EXPLICAÇÃO:
  - GamePool é atualizado apenas quando necessário (a cada 500ms)
  - Múltiplas chamadas dentro do intervalo reutilizam o cache
  - Reduz chamadas de 60/segundo para 2/segundo

================================================================================
4. SLEEP DINÂMICO
================================================================================

PROBLEMA:
  Wait(0) roda a cada frame (~16ms em 60fps), consumindo CPU constantemente.

ANTES (ruim):
  CreateThread(function()
      while true do
          local sleep = 1000
          
          if isHoldingBoombox then
              sleep = 0  -- PROBLEMA: 60 execuções por segundo!
          end
          
          Wait(sleep)
      end
  end)

DEPOIS (otimizado):
  CreateThread(function()
      while true do
          local sleep = 1000  -- Idle: verifica 1x por segundo
          
          if isHoldingBoombox then
              sleep = 50  -- Ativo: 20x por segundo (suficiente)
          elseif isNearBoombox then
              sleep = 100  -- Próximo: 10x por segundo
          end
          
          Wait(sleep)
      end
  end)

REGRAS DE SLEEP:
  - Nunca use Wait(0) em loops de produção
  - Mínimo recomendado: Wait(50) para interações
  - Idle/standby: Wait(500) a Wait(1000)
  - Verificações periódicas: Wait(5000) a Wait(15000)

================================================================================
5. LOOPS OTIMIZADOS
================================================================================

PROBLEMA:
  ipairs() cria iteradores. # operator é mais rápido para arrays numéricos.

ANTES (mais lento):
  for _, item in ipairs(myTable) do
      -- processar
  end

DEPOIS (mais rápido):
  for i = 1, #myTable do
      local item = myTable[i]
      -- processar
  end

PROBLEMA 2:
  pairs() é necessário para tabelas não-sequenciais, mas evite quando possível.

DICA:
  - Use arrays numéricos quando a ordem importa
  - Use # operator para contagem
  - Evite pairs() em loops muito frequentes

================================================================================
6. VARIÁVEIS LOCAIS
================================================================================

PROBLEMA:
  Acessar variáveis globais é mais lento que locais.

ANTES (ruim):
  function ProcessBoombox()
      local coords = GetEntityCoords(PlayerPedId())
      -- 'coords' recriado a cada chamada
  end

DEPOIS (otimizado):
  local playerCoords = vector3(0, 0, 0)
  
  function UpdatePlayerCoords()
      playerCoords = GetEntityCoords(PlayerPedId())
  end
  
  function ProcessBoombox()
      -- usa playerCoords cacheado
  end

HIERARQUIA DE VELOCIDADE (mais rápido para mais lento):
  1. Variáveis locais da função
  2. Variáveis locais do arquivo (upvalues)
  3. Variáveis globais
  4. Índices de tabela

================================================================================
7. CONSOLIDAÇÃO DE THREADS
================================================================================

PROBLEMA:
  Múltiplos CreateThread criam overhead de scheduling.

ANTES (ruim):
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

DEPOIS (otimizado):
  CreateThread(function()
      while true do
          CheckBoomboxDistance()
          UpdateBoomboxVolume()
          CheckBoomboxInteraction()
          Wait(100)
      end
  end)

EXPLICAÇÃO:
  - Menos threads = menos overhead de context switching
  - Agrupe operações com intervalos similares
  - Mantenha threads separados apenas quando necessário (ex: NUI callbacks)

================================================================================
8. INTERVALOS INTELIGENTES
================================================================================

TABELA DE REFERÊNCIA:

  | Operação                    | Intervalo Recomendado |
  |-----------------------------|----------------------|
  | Renderização de texto 3D    | 0ms (necessário)     |
  | Controles/Input             | 0-50ms               |
  | Interação com objetos       | 50-100ms             |
  | Atualização de posição      | 100-200ms            |
  | Verificação de proximidade  | 200-500ms            |
  | Limpeza de entidades        | 5000-15000ms         |
  | Sincronização com servidor  | 1000-5000ms          |

DICA:
  Pergunte-se: "O jogador vai notar se isso atualizar 50ms mais tarde?"
  Se não, aumente o intervalo.

================================================================================
9. EARLY RETURNS E BREAKS
================================================================================

PROBLEMA:
  Continuar processando quando já encontrou o resultado.

ANTES (ruim):
  function FindMyBoombox()
      local found = nil
      local objects = GetCachedObjects()
      
      for i = 1, #objects do
          local obj = objects[i]
          if GetEntityModel(obj) == BOOMBOX_HASH then
              if NetworkGetEntityOwner(obj) == PlayerId() then
                  found = obj
                  -- Continua iterando mesmo após encontrar!
              end
          end
      end
      
      return found
  end

DEPOIS (otimizado):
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

PRINCÍPIO:
  - Use 'return' assim que tiver o resultado
  - Use 'break' para sair de loops
  - Use 'continue' (goto em Lua) para pular iterações desnecessárias

================================================================================
10. PRÉ-COMPUTAÇÃO DE DADOS
================================================================================

PROBLEMA:
  Processar dados estáticos repetidamente.

ANTES (ruim):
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

DEPOIS (otimizado):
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

================================================================================
11. BOAS PRÁTICAS GERAIS
================================================================================

EVITE:
  - Wait(0) em loops de produção
  - GetGamePool() sem cache
  - GetHashKey() repetido para mesmos valores
  - Criar tabelas dentro de loops frequentes
  - String concatenation em loops (use table.concat)
  - Funções anônimas repetidas

PREFIRA:
  - Variáveis locais sempre que possível
  - Cache de resultados custosos
  - Early returns/breaks
  - Pré-computação de dados estáticos
  - Reutilização de tabelas

FERRAMENTAS DE DEBUG:
  - Use 'resmon 1' no console F8 para monitorar consumo
  - Identifique scripts com > 0.5ms como problemáticos
  - Profile com GetGameTimer() para medir funções específicas

================================================================================
EXEMPLO DE PROFILING
================================================================================

function ProfiledFunction()
    local startTime = GetGameTimer()
    
    -- Código a ser medido
    HeavyOperation()
    
    local elapsed = GetGameTimer() - startTime
    if elapsed > 5 then  -- Se demorou mais de 5ms
        print(('[PERF] HeavyOperation levou %dms'):format(elapsed))
    end
end

================================================================================
RESUMO DE IMPACTO
================================================================================

As otimizações aplicadas neste script resultaram em:

  | Técnica                    | Economia Estimada |
  |----------------------------|-------------------|
  | Cache de GamePool          | ~40% do total     |
  | Sleep dinâmico             | ~30% do total     |
  | Cache de hash              | ~10% do total     |
  | Consolidação de threads    | ~10% do total     |
  | Outras otimizações         | ~10% do total     |
