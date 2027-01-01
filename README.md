# Bolt Competitive

**Bolt Competitive** é um servidor de FiveM de **campeonato PvP por times**. Os times se inscrevem pelo Discord e disputam várias quedas: até 20 times por queda, cada um sai da sua base com arma e veículo, e a safezone fecha até sobrar um. Abates e colocação somam pontos na tabela, e vence o campeonato quem pontuar mais. **O campeonato é automático**: inscrição, pagamento, times, resultado e tabela funcionam sozinhos; a staff só abre o campeonato, dá a largada de cada queda e encerra no final.

## Índice

- [Campeonato automático](#campeonato-automático)
- [Como funciona uma partida](#como-funciona-uma-partida)
- [Sistemas](#sistemas)
- [Comandos e teclas](#comandos-e-teclas)
- [Como jogar](#como-jogar)

## Campeonato automático

| Etapa | O que acontece sozinho |
|---|---|
| **Inscrição** | o jogador clica em **Inscrever** no Discord e o bot abre um tópico privado para ele |
| **Pagamento** | o bot gera o PIX com QR Code, confirma o pagamento e libera a inscrição; campeonato grátis pula esta etapa |
| **Time** | o jogador escolhe a tag de até 3 letras; o bot entrega o cargo, dá o nome ao time, cria os canais de texto e de voz e divulga a inscrição |
| **Elenco** | o dono da inscrição marca os jogadores em um canal e o bot entrega ou tira o cargo |
| **Entrada no jogo** | o servidor lê o cargo do Discord e coloca cada um no seu time |
| **Queda** | a safezone, os abates, as eliminações e as colocações são controlados pelo servidor |
| **Resultado** | o servidor identifica o vencedor, trata empates, anuncia e encerra a queda |
| **Tabela** | abates e colocações são salvos e a página da tabela se atualiza |
| **Próxima queda** | a partida é zerada e o jogo reinicia sozinho |
| **Encerramento** | ao encerrar, o bot tira os cargos, apaga os canais, limpa as tags e mostra o resumo |

A staff só abre o campeonato, dá a largada de cada queda e encerra no final.

**Como o vencedor é decidido:** vence o último time vivo. Na zona final há 30 segundos, e vence o único time vivo dentro dela; com dois ou mais dentro, é empate. Sem ninguém dentro, decide quem tem mais abates. Dois últimos times eliminados com até 3 segundos de diferença também empatam.

## Como funciona uma partida

1. **Entrada.** O jogador passa pela fila, pelo anticheat e pela checagem do Discord. É preciso ter Steam e Discord vinculados.
2. **Time.** O cargo no Discord define o time: 20 times de até 5 jogadores.
3. **Base.** Cada time nasce em uma base. São 20, embaralhadas entre os times, cada uma com três NPCs, abertos com `E`: **armas**, **veículos** e **loja in-game** (a loja CentralCart, com VIPs, skins e caixas, sem sair do jogo; também abre pelo menu de pausa).
4. **Início.** A staff dá a largada. Há 30 segundos de preparação.
5. **Safezone.** A zona fecha em etapas de 150 segundos, de 3.500 m até 5 m de raio. O dano fora dela sobe a cada etapa.
6. **Eliminação.** Quem perde a vida fica caído e pode ser reanimado ou carregado por aliados. Sem ninguém de pé no time, o time é eliminado e a colocação aparece para todos.
7. **Pontos.** O resultado da queda soma na tabela do campeonato. O jogo fica pronto para a próxima.

| Resultado | Pontos |
|---|---|
| Abate | 1 |
| 1º lugar | 15 |
| 2º lugar | 7 |
| Empate | 10 |

## Sistemas

| Área | O que tem |
|---|---|
| **Partida** | 20 bases, safezone em etapas, eliminação por time, placar e feed de mortes |
| **Trabalho em equipe** | reanimar e carregar aliados, totem para trazer de volta, bolsas de vida e munição, marcação de local, nomes e contorno dos aliados |
| **Combate** | hotbar personalizável, mira personalizada, primeira pessoa, zoom e fumaça própria |
| **Treino** | área para aquecer antes da partida, sem contar nas estatísticas |
| **Visual** | skins de arma e faca, caixas, roupas, barbearia, danças e sprays |
| **Trocas** | troca de skins entre jogadores |
| **Estatísticas** | abates, mortes, sequências, distância e tabela do campeonato |
| **Loja e VIPs** | loja dentro do jogo com entrega automática |
| **Discord** | inscrição, pagamento, times, atendimento e avisos pelo bot |
| **Anticheat** | proteção própria na entrada e durante a partida |

## Comandos e teclas

As teclas são as padrão e podem ser trocadas nas configurações.

| Tecla | Ação | Tecla | Ação |
|---|---|---|---|
| `E` | reanimar, abrir loja, usar totem | `TAB` | placar |
| `Y` | carregar aliado caído | `CAPS LOCK` | organizar hotbar |
| `F6` | cancelar reanimação | `T` | chat |
| `CTRL` | agachar | `U` | chat global ou do time |
| `ALT` | zoom (segurar) | `M` | ampliar mapa |
| `H` | primeira pessoa | `B` | nomes dos aliados |
| Botão do meio | marcar local | `O` | contorno dos aliados |
| `G` | treino | `F1` | skins |
| `N` | roda de danças (segurar) | `F2` | caixas |
| `K` | pichar (toque) e roda de sprays (segurar) | `F5` | painel de danças |

### Jogador

`/spec` espectador · `/trade` troca · `/mira` mira · `/seat 1 a 4` banco do veículo · `/colete` mostrar colete · `/attachs` acessórios · `/moreno`, `/branco`, `/homem` personagem · `/fps` filtro visual · `/clearchat` limpar chat · `/vip` VIPs ativos · `/fila` tamanho da fila

## Como jogar

1. Inscreva-se no campeonato pelo [Discord](https://discord.gg/boltgg).
2. Pague o PIX, se o campeonato for pago, e crie a tag do seu time.
3. Marque os jogadores do seu time no canal indicado.
4. Deixe a Steam e o Discord abertos e entre pelo FiveM.
5. Aperte `G` para treinar antes da largada.
