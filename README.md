# Entre Nós — O Jogo das Verdades

Jogo de conversas para dois adultos. HTML/CSS/JS sem dependências, sem servidor e sem transmissão de respostas. 180 perguntas (6 categorias × 3 níveis × 10 perguntas). Progresso local por navegador; não há sincronização entre dispositivos. Qualquer pergunta pode ser pulada.

## Publicar gratuitamente no GitHub Pages
1. Crie um novo repositório público, por exemplo `entre-nos` em https://github.com/new. Não use um repositório de outro projeto.
2. Extraia o ZIP e envie os arquivos da pasta para a raiz do repositório (`Add file` > `Upload files`), incluindo os arquivos de ícone. Faça o commit na branch `main`.
3. Em `Settings` > `Pages`, escolha `Deploy from a branch`, branch `main`, pasta `/ (root)` e salve. O GitHub indicará a URL quando a publicação estiver pronta.
4. Abra a URL no Chrome do Android. Use o menu do navegador para instalar/adicionar à tela inicial, quando disponível. O service worker permite uso offline após o carregamento inicial bem-sucedido.

O site e o código de um repositório público ficam acessíveis a terceiros. Os nomes iniciais são Matheus e Vitória; podem ser alterados em Configurações (os nomes alterados ficam apenas no dispositivo). Se preferir não publicar esses nomes, altere `names` em `game.js` antes de publicar. Nenhuma resposta é coletada. O histórico de perguntas pode ser visto por quem tiver acesso ao mesmo navegador.

## Modos
- Aleatório: escolhe uniformemente uma categoria entre as elegíveis e uma pergunta disponível nela.
- Categoria: escolhe uniformemente uma pergunta disponível na categoria selecionada.
- Progressivo: sobe de nível a cada seis perguntas concluídas nesse modo; usa outros níveis restantes se o nível alvo acabar.
- Perguntas puladas são retiradas do sorteio; histórico registra o status. Os turnos alternam ao concluir ou pular.

## DLCs
Adicione objetos à lista `ENTRE_NOS_QUESTIONS` em `questions.js`. Cada pergunta tem `id` globalmente único e estável, `category` (descobertas, romance, confidenciais, dificeis, futuro, intimidade), `level` (1 a 3), `pack` e `text`. Não reutilize IDs. Novas perguntas entram no baralho sem apagar o histórico. Atualize a versão do cache em `sw.js` ao publicar mudanças. A seleção individual de pacotes poderá ser implementada futuramente.

## Testar localmente
`python -m http.server 8000` e abra `http://localhost:8000`. Execute `node test.js` para testar a lógica. A versão HTML avulsa entregue separadamente funciona sem instalação; armazenamento de arquivos locais depende do navegador.
