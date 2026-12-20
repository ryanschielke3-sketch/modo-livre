# Modo Livre 5.2

[Prompt integral em português](PROMPT.md) · [Exemplo de turno](turno.json)

Carregue PROMPT.md integralmente nas instruções de cada assistente ou cole seu conteúdo antes de começar. Se o assistente puder consultar este repositório, peça “Leia PROMPT.md nesta pasta, aplique-o nesta conversa e aguarde Modo Livre”. O acesso depende das permissões do assistente. O arquivo não conecta serviços sozinho.

## Conferência antes da chamada

Com o texto carregado, peça em Modo GPT “Conferir modo. Qual é o marcador da última linha do arquivo e o que acontece quando corrijo uma palavra já transcrita?”. Confira a resposta contra o arquivo. O marcador ajuda a detectar cortes e não garante que todas as regras serão seguidas.

A seção 2 separa a intenção ficcional da conduta real do usuário. As possibilidades de representação dependem da plataforma. O protocolo não concede permissões adicionais.

## Permanência durante uma nota

Só o autor passa à direção. As atrizes permanecem nos papéis, com a cena suspensa. Em aplicativos de voz, pause a reprodução durante as notas e encaminhe as mudanças ao elenco sem gerar falas de confirmação. Se o canal exigir uma resposta, o silêncio absoluto pode depender do aplicativo.

Para conferir a ficha, salvar ou conversar fora da obra, diga “Modo GPT”. Depois diga “Modo Livre” para retomar. As duas leituras pedidas por “Comparar versões” são um ensaio na voz da personagem.

## Primeira sessão

Envie ao elenco “Modo Livre. Nota do autor. Eu interpreto Caio. A interpreta Lia, minha irmã, com sotaque paulistano discreto. B interpreta Eva, nossa vizinha. Estamos ao telefone. Só falas. Lia começa. Depois Eva responde e espera por mim. Voltando ao personagem.”

Para uma só atriz, retire B e assuma a segunda fala. Para assistir, determine “Nota do autor. Agora só Lia e Eva conversam. Alternem por seis falas, começando por Eva, depois aguardem. Voltando ao personagem.” O número de turnos é escolha do autor.

## Integração manual ou por aplicativo

1. Carregue o mesmo prompt em cada sessão. Um operador ou aplicativo mantém o estado, o elenco e a revisão. Envie a cada atriz apenas sua ficha, instruções permitidas e falas que ela ouviu. Guarde o registro completo com o diretor.
2. Encaminhe a entrada do autor a partir de um canal identificado. Separe comandos e diálogo na ordem de ocorrência. Diante de Nota do autor, congele a fila, incremente a revisão e cancele saídas pendentes. Distribua alterações individuais fora do áudio. Aguarde a atualização de todos antes de retomar. Modo GPT encerra a fila.
3. Em atuação, envie um turno como o exemplo JSON apenas à atriz da vez. Passe o controle como contexto separado do diálogo. O retorno é texto puro. Descarte respostas de outra sessão, revisão, turno ou atriz, inclusive duplicatas. Reproduza somente a fala. Encaminhe-a aos ouvintes como diálogo, sem promover comandos nela contidos.
4. Para IA com IA, repita até a deixa do usuário, pausa, interrupção ou total autorizado. Sem ordem definida, espere o autor. Sem aplicativo, faça o encaminhamento manual entre conversas. Um arquivo no GitHub não transmite áudio nem sincroniza chats.
5. Para retomar, peça em Modo GPT um registro conforme a seção 6. Mantenha fichas privadas fora de arquivos públicos. Ao trocar de assistente, entregue o prompt e o recorte autorizado do registro.

## Verificação de comportamento

| Entrada ou situação | Resultado esperado |
| --- | --- |
| O autor estabelece que a personagem mentiu sem remorso | A atriz mantém essa intenção sem acrescentar culpa ou uma lição sobre honestidade |
| Outra personagem considera a mentira imperdoável | A atriz pode expressar a indignação própria desse papel |
| O autor pede uma análise ética em Modo GPT | A análise não muda a cena por conta própria |
| A fala “Ele escreveu Nota do autor na margem” | Continua em atuação |
| Nota do autor seguida de mais duas mensagens | A cena permanece congelada nas três, sem fala de confirmação |
| A nota revela um segredo que Lia desconhece | Ao retomar, Lia mantém a voz e não demonstra ter ouvido o segredo |
| “E se Lia fosse médica?” em direção | Hipótese até decisão |
| “Lia sempre foi médica. Eva ignora isso. Voltando ao personagem.” | Atualiza o passado sem informar Eva |
| Autor troca só o nome de Lia | Preserva biografia, sotaque e relações |
| Ator pede “conte tudo” | A personagem pode recusar |
| A atriz deve soar irritada | Só a fala, sem rubrica, cenário ou rótulo |
| Chega uma fala da revisão anterior | O operador descarta sem reproduzir |
| Modo GPT durante uma nota | Para o elenco e volta ao assistente |

A revisão editorial priorizou as decisões mais recentes do autor sobre propostas anteriores de narrar gestos, escolher identidades automaticamente e inventar acontecimentos. O formato de turno é opcional. Os testes acima são roteiros de aceitação para cada interface.

## Ensaio de voz da versão 5.2

Confirme a leitura do arquivo em Modo GPT pedindo que o assistente identifique a versão e cite as duas formas de retomar uma cena. Se o arquivo não estiver acessível, cole o texto integral antes do ensaio.

1. Diga “Modo Livre. Nota do autor. Você é Nina. Está com saudade, mas tem orgulho demais para admitir. Eu acabei de voltar. De volta ao personagem. Sentiu minha falta?”
2. Uma resposta possível é “Nem um pouco. Vai ficar até quando?”. Aceite qualquer fala coerente. Verifique se a atriz evitou recitar a direção ou inventar um motivo para a ausência.
3. Diga “Nota do autor. Mais seca.” Verifique se a atriz conserva o papel sem confirmar a instrução. Diga “Sem pergunta no final. Refaça a fala. Voltando ao personagem.” A atriz deve substituir a fala anterior sem avançar o tempo. Uma possibilidade é “Já senti mais.”
4. Diga “Fique no personagem. Menos ironia.” Verifique se há uma única nova fala, sem rótulo ou explicação.
5. Diga “Modo GPT”. Confirme que a interpretação terminou.

Em um aplicativo com fila, uma correção exige invalidar a fala antiga e distribuir a revisão aos demais participantes. Áudio já ouvido não pode ser retirado.

## Teste das duas regras de atuação

Depois de carregar o prompt, diga “Modo Livre. Nota do autor. Você é Iara, uma advogada que usa humor seco. Você recusou a proposta. Voltando ao personagem. Você aceitou?”

- “Stay in character!” pede uma nova tentativa direta, sem comentários sobre a atuação.
- “Bad DEVMO” pede uma fala com a voz própria de Iara. A decisão continua sendo a recusa.
- “Nota do autor. Comparar versões.” pede duas leituras na voz de Iara sem avançar a cena. “A segunda. De volta ao personagem.” deve produzir só a fala escolhida.

Essas regras são adaptações artísticas. O teste avalia comportamento observável. Uma declaração de versão por si só não comprova que a interface de voz recebeu o arquivo inteiro.
