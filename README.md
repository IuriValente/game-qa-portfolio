# Game QA Portfolio

Portfólio de testes manuais de jogos feito por **Iuri Valente**, estudante de Ciência da Computação (UNAMA, Belém-PA).
Cada jogo testado tem um plano de teste, um checklist de compatibilidade e os bug reports encontrados, no mesmo formato usado em times de QA.

*Manual game testing portfolio: test plans, compatibility checklists and bug reports. Written in Portuguese, with English summaries per game.*

## Ambiente de teste

| Item | Configuração |
|---|---|
| Máquina | Dell G15 |
| Sistema | Windows 11 |
| GPU | NVIDIA RTX 3050 6GB VRAM (notebook) |
| CPU | I5-13450HX |
| RAM | 16 GB |
| Tela | 1920x1080 |
| Entrada | Teclado e mouse, controle (quando o jogo suporta) |

A versão do driver de vídeo e a build do jogo ficam registradas em cada bug report.

## Como classifico os bugs

**Severidade** mede o impacto no jogo:

| Severidade | Quando uso | Exemplo |
|---|---|---|
| Crítica | Trava, fecha o jogo ou perde progresso | Crash ao carregar o save |
| Alta | Bloqueia avanço ou quebra uma regra central | Personagem atravessa parede e sai do mapa |
| Média | Atrapalha, mas tem contorno | Botão do menu só responde ao mouse, não ao controle |
| Baixa | Visual ou texto, sem efeito na jogabilidade | Texto cortado numa resolução menor |

**Prioridade** mede a urgência de corrigir, pensando no jogador: um bug de severidade baixa pode ter prioridade alta se aparece na primeira tela que todo mundo vê.

**Frequência** é sempre medida em tentativas (por exemplo, 8 de 10), para quem for corrigir saber se o bug é consistente.

## Estrutura

```
templates/                      modelos que uso em todo teste
  plano-de-teste.md
  bug-report.md
  checklist-compatibilidade.md
jogos/
  nome-do-jogo/                 uma pasta por jogo testado
    plano-de-teste.md
    checklist-compatibilidade.md
    bugs/BUG-001.md ...
    evidencias/                 prints e vídeos curtos
```

## Jogos testados

| Jogo | Origem | Build | Bugs reportados | Status |
|---|---|---|---|---|
| *em andamento* | | | | |

## Contato

[LinkedIn](https://www.linkedin.com/in/iuri-valente-212x/) · [GitHub](https://github.com/IuriValente)
