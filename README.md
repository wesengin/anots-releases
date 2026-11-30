# Anots

**Anotações, agenda e tudo o que você quer jogar, assistir e estudar, num app só para Windows.**

O Anots abre rápido, fica na bandeja e anota de qualquer lugar com um atalho. Ele organiza lembretes e listas em
categorias (Trabalho, Jogos, Animes, Séries, Estudo e Geral, além das que você criar), mostra tudo numa agenda e
busca sozinho capas, notas, episódios e preços a partir do nome ou do link.

Este repositório guarda só as **versões prontas para instalar** (e é de onde o próprio app busca atualizações).

![Loja Steam dentro de Lançamentos](imagens/loja-steam.png)

## Baixar

Vá em [**Releases**](https://github.com/wesengin/anots-releases/releases/latest) e escolha:

| Arquivo | Para quem | Atualiza sozinho? |
| --- | --- | --- |
| `Anots-Setup-<versão>.exe` | **Recomendado.** Instala só para o seu usuário (sem administrador), com atalhos. | Sim: o app baixa e instala a versão nova |
| `Anots-Portable-<versão>.zip` | Portátil em pasta: extraia e abra `Anots\Anots.exe`. | Avisa e abre a página para baixar |
| `Anots-Portable-<versão>.exe` | Portátil em arquivo único (demora uns segundos a mais para abrir). | Avisa e abre a página para baixar |

> O instalador não tem assinatura digital. Na primeira vez o Windows pode mostrar "O Windows protegeu o computador":
> clique em **Mais informações → Executar assim mesmo**.

## O que ele faz

- **Captura rápida**: `Ctrl+Alt+N` abre uma janelinha em qualquer lugar. Escreva livre — `Reunião sexta 14h !!! #cliente`,
  `Pagar boleto dia 10`, `/j zerar Hollow Knight` — e ele entende data, hora, prioridade, tags e categoria.
- **Jogos, animes e séries com dados automáticos**: digite o nome ou cole o link (Steam, MyAnimeList, AniList, IMDb,
  JustWatch, Metacritic, YouTube) e vêm capa, nota, episódios, próximo episódio e preço.
- **Agenda** de mês e semana com as capas, arrastar para remarcar, e "feito hoje" sem concluir a série inteira.
- **Lançamentos em destaque**: animes da temporada, séries e jogos com nota alta, e os rankings da loja Steam
  (Lançamentos populares, Mais vendidos e Mais aguardados).
- **Quero comprar**: compara o preço do jogo na Steam, Nuuvem, Instant Gaming e GOG, destaca o menor e guarda o
  menor preço já visto.

  ![Quero comprar](imagens/quero-comprar.png)

- **Onde assistir e onde jogar**: streaming no Brasil (JustWatch) e lojas de PC com preço, direto no painel do item.

  ![Painel do jogo](imagens/painel-do-jogo.png)

- **Descobrir**: sorteia sugestões do catálogo inteiro por tipo e gênero.
- **Contas conectadas (opcional)**: MyAnimeList (importa a lista e envia status, nota e episódios) e Steam (lista
  de desejos, tempo de jogo e jogados recentemente).
- **Backup**: automático no computador e, se quiser, numa pasta sincronizada ou no seu Google Drive.
- **7 visuais** (Meia-noite, Retrô, Futurista, Terminal, Arcade, Sakura, Minimalista), claro/escuro e uso completo
  pelo teclado.

## Atualizar

Em **Configurações → Geral → Atualizações**, clique em **Procurar atualização**:

- **Versão instalada**: se houver versão nova, ela é baixada em segundo plano e o botão **Reiniciar e instalar**
  conclui. Suas anotações continuam no lugar.
- **Versão portátil**: o app avisa e abre esta página para você baixar a versão nova.

## Do portátil para o instalado (sem perder nada)

No app portátil, vá em **Configurações → Backup e dados → Levar para a versão instalada**. Ele guarda um backup
completo (anotações e fotos) que a versão instalada encontra e oferece importar na primeira vez que abrir.
Também dá para fazer à mão: **Exportar backup completo** no portátil e **Importar** no instalado.

## Seus dados

Tudo fica no seu computador (`%APPDATA%\Anots\` no instalado, `Anots-dados\` ao lado do portátil). O app só acessa a
internet para buscar dados públicos dos títulos (capas, notas, preços, episódios) e, se você ligar, para as contas
conectadas e o backup na nuvem. Não há cadastro, anúncios nem coleta de dados.

## Feito com

Electron, React e TypeScript. Uso pessoal; as notas e preços vêm de fontes públicas (Steam, MyAnimeList, AniList,
IMDb, JustWatch, Metacritic, GOG, Nuuvem, Instant Gaming), respeitando os limites de cada uma.
