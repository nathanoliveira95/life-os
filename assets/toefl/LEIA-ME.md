# TOEFL iBT 2026 • Banco independente de prática

O pacote reúne 1.016 exercícios originais em inglês, com feedback em português brasileiro. Inclui 520 MP3 de voz sintética, cerca de 44 minutos de material sonoro, 12 treinos mistos e um leitor local. A organização segue os tipos de tarefa divulgados pela ETS para a prova a partir de 21 de janeiro de 2026. O conteúdo foi criado para prática independente, sem afiliação ou validação da ETS.

## Teste rápido

1. Extraia o ZIP inteiro. Mantenha a pasta `audio` ao lado de `abrir.html`.
2. Abra `abrir.html` em um navegador atualizado. Use **Treino misto** para percorrer as quatro seções ou escolha uma seção e uma tarefa. Para entrar diretamente num exercício, use seu código na busca com os filtros limpos.
3. Clique no relógio para iniciar ou pausar. Em Listening, ouça antes de responder. Para questões de um mesmo diálogo, o leitor indica que o áudio se repete. Os arquivos estão disponíveis para nova audição.
4. Em Speaking, clique em **Gravar resposta** depois de ouvir a pergunta. O navegador pode exigir permissão de microfone e um contexto seguro. Caso o navegador limite o arquivo local, execute `python -m http.server 8080 --bind 127.0.0.1` na pasta extraída e acesse http://127.0.0.1:8080/abrir.html. Outra opção é responder em voz alta e comparar com a referência.
5. Confira a resposta e use **Marcar como revisado**. O leitor tenta guardar apenas os IDs revisados no armazenamento local do navegador. Gravações, redações e respostas não são enviadas nem salvas. Copie a redação antes de trocar de questão ou refazer. O contador registra revisão, sem atribuir nota.

Para experimentar os formatos, procure RA01-1 para leitura acadêmica, LC01-1 para conversa, WB001 para gramática, WD01 para discussão e SI01-1 para entrevista.

## O que entra na contagem

| Seção | Código | Tarefa | Unidades | Organização |
|---|---|---|---:|---|
| Reading | RW | Complete the Words | 40 | 40 parágrafos de 10 lacunas |
| Reading | RD | Read in Daily Life | 60 | 20 documentos com 3 perguntas |
| Reading | RA | Read an Academic Passage | 60 | 12 textos com 5 perguntas |
| Listening | LR | Listen and Choose a Response | 100 | 100 estímulos independentes |
| Listening | LC | Listen to a Conversation | 32 | 16 diálogos com 2 perguntas |
| Listening | LN | Listen to an Announcement | 32 | 16 avisos com 2 perguntas |
| Listening | LT | Listen to an Academic Talk | 48 | 12 miniaulas com 4 perguntas |
| Writing | WB | Build a Sentence | 240 | 12 tópicos de gramática com 20 itens |
| Writing | WE | Write an Email | 16 | 3 objetivos e uma resposta-modelo por cenário |
| Writing | WD | Write for an Academic Discussion | 12 | Pergunta do professor, 2 intervenções e um modelo |
| Speaking | SR | Listen and Repeat | 280 | 40 situações com 7 frases |
| Speaking | SI | Take an Interview | 96 | 24 entrevistas com 4 perguntas |

Cada parágrafo de 10 lacunas vale uma unidade. Cada pergunta de compreensão, cada fala a repetir e cada pergunta de entrevista vale uma unidade. O aluno pode preencher 400 lacunas no total. Os treinos mistos são seleções do banco e não aumentam a contagem.

Os 12 treinos têm 48 exercícios cada, sem sobreposição entre eles. Cada um reúne 1 parágrafo com lacunas, 3 questões cotidianas, 5 acadêmicas, 16 de Listening, 12 de Writing e 11 de Speaking. Os outros 440 exercícios ficam disponíveis no banco completo para prática dirigida. O conjunto privilegia a variedade de tarefas e a prática de produção. A distribuição difere da prova adaptativa.

## Integração no app

Escolha uma representação para importar, evitando duplicar o banco.

| Arquivo | Uso sugerido |
|---|---|
| `TOEFL_1016.json` | Objeto completo com metadados, rubricas, treinos e `items`. Cada item inclui `solution`. |
| `itens.jsonl` | Os mesmos itens com gabarito, um objeto por linha, para importação em lotes. |
| `questoes.json` | Versão que omite `solution`. Adequada para a tela de prática. |
| `respostas.json` | Objeto indexado por ID com soluções, modelos e transcrições. Mantenha no servidor se quiser controlar o acesso. |
| `catalogo.csv` | Índice de metadados em UTF-8 com ponto e vírgula como delimitador. |
| `audio.json`, `audio/` | Índice de duração, associação com IDs e 520 arquivos MP3. |
| `validar.py` | Validador de estrutura para Python 3.9 ou superior, sem dependências externas. |
| `abrir.html` | Leitor de demonstração que inclui o banco e os gabaritos no código. Destinado ao teste local. |

No arquivo completo, `id` é a chave estável. `group_id` identifica as unidades que pertencem ao mesmo contexto. Ordene por `position` dentro do grupo. Para sortear uma série de repetição, sorteie o grupo e preserve as sete falas. Em Listening, reproduza cada caminho de `audio` apenas uma vez por grupo se quiser restringir repetições. Em Speaking há um arquivo por item. O tempo do clipe fica em `duration_ms`. O campo `seconds` orienta a resposta, em segundos, separadamente da reprodução.

### Como interpretar cada tipo

- `cloze` — renderize `text` com uma entrada por sequência de sublinhados. A posição em `gaps` corresponde à posição em `solution.answers`. Compare a terminação com `missing` sem diferenciar maiúsculas. Para um teclado de palavra inteira use `full`. `full_text` contém o texto restaurado. Aceite revisão manual em caso de alternativa plausível.
- `choice` — apresente `options` na ordem gravada. O índice correto é `solution.index`, começando em zero. A alternativa correta também está em `solution.answer`. Ao embaralhar novamente, preserve o índice original de cada alternativa.
- `order` — apresente o contexto em `text`, fixe `prefix` e `ending` e mova só `pieces`. Compare a sequência com `solution.order`. Uma ordem diferente pode ser gramatical, especialmente com advérbios. O leitor exibe a ordem de referência nesses casos.
- `email` — apresente `recipient`, `subject`, `prompt` e `requirements`. Use sete minutos. Os três objetivos são específicos do cenário.
- `discussion` — apresente `professor` e `posts`. Use dez minutos e a orientação de pelo menos 100 palavras. O aluno deve apoiar sua posição e acrescentar uma ideia. Não aplique reprovação automática por contagem.
- `repeat` — reproduza o MP3, depois capture a fala por 8 a 12 segundos. A frase-alvo está em `solution.answer`. Use o cenário textual como contexto. A sequência não inclui ilustrações.
- `interview` — reproduza a pergunta, permita 45 segundos para a resposta e avance na sequência. `solution.starter` é um exemplo de começo, a ser desenvolvido. Avalie elaboração e clareza, sem exigir que o aluno adote essa opinião.

Para produção aberta, combine `rubrics_pt[kind]` com o modelo ou início de resposta disponível em `solution`. O exemplo de escrita é uma das respostas possíveis. No áudio, `solution.transcript` fornece turnos de fala com locutor e texto para revisão. Evite mostrar a transcrição antes da tentativa. O leitor permite comparar e ouvir. Não classifica pronúncia ou redações automaticamente.

### Exemplo de importação com JavaScript no servidor

```js
import { readFile } from 'node:fs/promises'
const load = async path => JSON.parse(await readFile(path, 'utf8'))
const banco = await load('questoes.json')
const respostas = await load('respostas.json')
const indice = new Map(banco.items.map(item => [item.id, item]))
const treino = banco.sets[0].items.map(id => indice.get(id))
const item = indice.get('LC01-1')
const corrigir = (id, escolha) => respostas[id].index === escolha
console.log(treino.length, item.audio, corrigir(item.id, 0))
```

## Dificuldade, controles e limites

A classificação editorial reúne 211 questões B1, 560 B2 e 245 C1. Os níveis indicam complexidade estimada da tarefa e se destinam à filtragem. Use dados reais de acerto e tempo para calibrar o banco antes de utilizá-lo como avaliação. Os tempos de leitura, compreensão e montagem são sugestões de treino. O pacote não reproduz a seleção adaptativa da ETS e não estima uma pontuação oficial.

Os 520 MP3 de demonstração foram sintetizados com CMU Flite, vozes SLT e RMS. Pode haver diferenças de pronúncia, ritmo e entonação em relação à fala natural. Para publicação, faça uma revisão pedagógica e auditiva, em especial das questões de repetição. As transcrições permitem substituir as gravações sem alterar IDs. Após trocar os arquivos, atualize as durações.

Execute `python validar.py` para conferir o pacote original. O teste verifica IDs, blocos, opções, chaves, lacunas restauradas, relações com os MP3, formatos alternativos e treinos. Os 332 itens de múltipla escolha têm 83 chaves em cada posição. Também foi verificada a decodificação dos MP3 na geração. Isso não constitui validação psicométrica nem revisão humana de cada item.

## Referências da estrutura

- [ETS — Conteúdo e estrutura do TOEFL iBT](https://www.br.ets.org/toefl/test-takers/ibt/about/content.html)
- [ETS — TOEFL iBT Test Overview, exemplos e critérios por tarefa](https://www.ets.org/pdfs/toefl/toefl-ibt-test-overview.pdf)
- [ETS — Teacher Resources, Practice Test 2](https://www.ets.org/pdfs/toefl/toefl-ibt-teachers-resources-practice-test-2.pdf)

As referências orientaram o formato. Textos, perguntas, alternativas e respostas de prática foram criados para este banco.
