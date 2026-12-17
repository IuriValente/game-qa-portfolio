# Plano de teste: Nome do jogo

**Build testada:** X.Y.Z
**Origem:** Steam (demo) / itch.io
**Período:** dd/mm/aaaa a dd/mm/aaaa
**Tempo total de teste:** X horas

## Objetivo
O que este ciclo de teste quer verificar, em uma ou duas frases.

## Escopo

**Dentro do escopo**
- Menu principal e opções (vídeo, áudio, controles)
- Tutorial e primeira fase
- Salvar e carregar
- Colisão e movimentação do personagem

**Fora do escopo**
- Multiplayer online
- Conquistas da Steam

## Tipos de teste
- **Funcional:** cada opção do menu faz o que diz
- **Exploratório:** sessões de 30 minutos tentando quebrar mapa, colisão e sequência de eventos
- **Compatibilidade:** ver `checklist-compatibilidade.md`
- **Regressão:** quando sair build nova, refazer os passos dos bugs já reportados

## Casos de teste

| ID | Área | Passos resumidos | Resultado esperado | Resultado | Bug |
|---|---|---|---|---|---|
| TC-01 | Menu | Abrir Opções > Vídeo e trocar a resolução | Resolução aplicada sem reiniciar | | |
| TC-02 | Save | Salvar na fase 1, fechar o jogo e carregar | Volta no mesmo ponto, com o mesmo inventário | | |
| TC-03 | Controle | Navegar o menu inteiro só com o controle | Todos os itens acessíveis | | |

## Critério de encerramento
Todos os casos executados e cada falha registrada com bug report.

## Resumo (English)
Short summary of scope, number of test cases run and bugs found.
