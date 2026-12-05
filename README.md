# White Label para construtoras — estudo de caso de engenharia de qualidade

> Vitrine pública de um projeto pessoal, mantida por **Allan Cardoso Messias** (QA Sênior).
> O código-fonte fica em repositório privado. **Acesso completo sob solicitação**, pelo [LinkedIn](https://www.linkedin.com/in/allan-messias-23a16a11b).

Uma única base de código que publica o site de várias construtoras, cada uma com sua marca, seu domínio e seu portfólio de empreendimentos. Construí o projeto com um agente de IA (Claude Code), no papel de dono do produto e responsável pela qualidade: eu defini as regras, o agente escreveu o código, e nada chega à `main` sem passar pelos testes e pelas regras de merge que eu defini.

Esta vitrine mostra **como a qualidade foi construída**, não só o resultado.

## Em 30 segundos

Números de 05/12/2026, depois do bloco 13B (pull request #44):

| O quê | Resultado |
|---|---|
| Testes automatizados | **4.962** |
| Formato da pirâmide | 82% unitário · 15% integração · 3% contrato e E2E |
| Mutation score (StrykerJS) | **100%** em oito pacotes (8.375 mutantes avaliados) |
| Testes de contrato (Pact) | 94, entre o site, o painel e os serviços |
| E2E (Playwright + axe) | 58 jornadas, **zero** violações graves de acessibilidade; em todo pull request com código, sem filtro, e toda semana em 4 navegadores |
| Isolamento entre construtoras | Suíte obrigatória `@isolamento` em todo endpoint com dados de cliente |
| Decisões registradas | 46 ADRs (registros de decisão de arquitetura) |
| Gates no CI | 11, incluindo cobertura, mutação, contratos, acessibilidade e segredos |
| Guardas do repositório | 14 testes que conferem o próprio projeto: pipeline, economia de minutos sem perder gate, variáveis de ambiente, contratos, imagens dos containers, ataque simulado, rastreamento, versões do ambiente de teste, rótulos, caracteres invisíveis e esta vitrine |

Esta vitrine é revista a cada bloco, e um teste no pipeline barra o pull request se ela ficar para trás. Veja a [linha do tempo](linha-do-tempo.md).

## O produto

Duas construtoras fictícias, o mesmo código. O domínio decide qual marca aparece, e nada de uma vaza para a outra:

| Construtora Aurora | Construtora Boreal |
|---|---|
| ![Vitrine da Construtora Aurora](evidencias/aurora-vitrine.jpg) | ![Vitrine da Construtora Boreal](evidencias/boreal-vitrine.jpg) |

Além do site público, já existem:

- o login com perfis (Keycloak) e o painel da plataforma e das construtoras;
- a gestão da equipe com limite de usuários por pacote e o histórico imutável de ações;
- o catálogo para todos os segmentos (residencial, empresarial, industrial e loteamentos), com venda e locação, busca, paginação e importação de unidades por planilha;
- a personalização do site pela própria construtora: identidade visual, textos, contatos, redes e seções, com rascunho, pré-visualização, publicação, histórico e restauração;
- o envio de logo, ícone da aba, capa e imagem de compartilhamento: cada imagem é conferida pelo conteúdo, refeita no servidor sem a localização GPS da foto e fica privada até a publicação;
- as fotos e plantas dos empreendimentos, pelo mesmo caminho seguro, em tamanhos prontos para cada aparelho, e fora do ar quando o empreendimento é despublicado;
- a seção "Onde comprar ou alugar" na página do empreendimento: a construtora escolhe quem vende cada empreendimento, e o site leva ao anúncio do parceiro, contando os cliques sem guardar dado pessoal. O parceiro não tem login, e a plataforma não controla estoque: a disponibilidade fica com quem vende.
- o formulário "Tenho interesse" no site, com aviso de privacidade e consentimento: a construtora acompanha os contatos no painel e apaga os dados quando o titular pede; o operador da plataforma vê só quantidades. A construtora recebe um aviso por e-mail sem dado do visitante, os dados somem sozinhos no fim do prazo de guarda e o administrador exporta a lista em planilha;
- o sistema inteiro em containers: os seis serviços, o painel e o site sobem com um comando, iguais em qualquer máquina com Docker, e o pipeline prova as imagens com um teste de fumaça e uma varredura de vulnerabilidades, e ataca o site e o painel no ar com o OWASP ZAP antes do merge;
- o rastreamento entre os serviços (OpenTelemetry, Tempo e Grafana): uma busca no site aparece como uma linha do tempo só, do site ao banco, e cada linha de log leva o identificador do rastreamento. Nada do visitante sai: nem filtros da busca, nem cookies, nem IP.

<details>
<summary>Mais telas: página do empreendimento, login e documentação da API</summary>

![Página de um empreendimento](evidencias/aurora-detalhe.jpg)

![Login da plataforma no Keycloak](evidencias/login-keycloak.png)

![Documentação OpenAPI do serviço de catálogo](evidencias/swagger-gestao.png)

</details>

## Meu papel

- **Regras do jogo:** defini as convenções que o agente segue em toda sessão: arquitetura, pirâmide de testes, quality gates, Conventional Commits e o ritual de cada entrega (branch → testes → relatório → PR → merge). Até 02/12/2026, cada merge esperou a minha aprovação; depois, com a esteira madura, autorizei o agente a fazer o merge sozinho, só com todos os gates verdes.
- **Planos antes do código:** cada bloco começou com um plano em linguagem de negócio, aprovado por mim, com as decisões novas destacadas.
- **Estratégia de testes e riscos:** defini os critérios e aprovei a estratégia, os gates e a matriz de riscos que guiam onde testar mais.
- **Sem atalhos:** teste afrouxado, `retry` para esconder instabilidade ou meta rebaixada nunca foram aceitos como solução.

Detalhes em [Trabalho com IA](trabalho-com-ia.md).

## Defeitos que os testes pegaram

Teste bom é o que encontra problema. Alguns exemplos reais:

| Defeito | Quem pegou | O que foi feito |
|---|---|---|
| Dois convites ao mesmo tempo, um em cada cópia do serviço, ocupavam a **última vaga** do pacote duas vezes | Teste de **integração** com duas cópias do serviço no mesmo banco | Trava por construtora. Resposta passou de `[201, 201]` para `[201, 409]`, com uma "prova de sensibilidade" para o teste não perder o poder de detectar a regressão |
| Quem não tinha permissão conseguia ocupar a trava de **outra** construtora antes de ser negado | **Mutação** (mutante sobrevivente) | Teste novo garantindo que o negado nunca toca a trava |
| Um teste antigo convidava pessoas para uma construtora que **não existia**, e passava | **E2E**, depois de uma regra nova | A regra virou 404 sem criar ninguém, e o teste passou a cadastrar a construtora de verdade |
| O E2E abria o histórico antes de o registro assíncrono chegar | **E2E no CI** | O teste passou a respeitar a consistência eventual (até 10 s), sem `sleep` fixo |
| A ficha usada pela edição trazia fotos e plantas só com o endereço público: quem editasse pelo painel **apagaria as imagens** sem perceber | **Desenho da tela de edição**, antes de qualquer uso | A ficha passou a trazer a chave do armazenamento, com testes de regressão unitário e de integração |
| A planilha baixada pelo painel perderia a marca de codificação, e o Excel mostraria as palavras acentuadas com símbolos no lugar dos acentos | **Unitário** do cliente HTTP | Leitura que preserva a marca; o teste falhava antes |
| No pipeline, um segredo chegava vazio ao E2E: o Turborepo só repassa as variáveis da lista, e localmente o teste rodava sem ele | **E2E no CI** | Variável incluída e um **teste-guarda** que confere toda variável lida pela configuração do E2E |
| O link de pré-visualização do site levava o token no caminho da URL: passava do limite do servidor e ficaria nos logs de acesso | **Integração HTTP** | Token num cabeçalho, mascarado nos logs |
| A mutação do painel chegou a 17 de 20 minutos no pipeline | **Aviso de tempo** no próprio pipeline | Bloco curto antes da entrega seguinte, sem cortar nada. [Ver o case](cases/mutacao-no-ci.md) |
| A rodada semanal do E2E nos 4 navegadores passou de 25 minutos e foi cancelada, sem nenhuma falha até ali | **Rodada semanal** | Um job por navegador, em paralelo, com teste-guarda |
| O serviço de construtoras deixaria de subir com o armazenamento de imagens fora do ar, derrubando o site inteiro | **Teste de integração** que sobe o serviço com as dependências desligadas | O armazenamento passou a ser preparado em segundo plano; só o envio de imagem falha até ele voltar |
| O envio de imagens do site passava na máquina local e recebia erro 500 no pipeline: o armazenamento reserva volumes de 30 GB por bucket, e o disco pequeno do CI só comportava o bucket do catálogo | **E2E no CI** | Volumes de 256 MB, um teste de integração com disco limitado a 8 GB que falhava antes da correção e um **teste-guarda** que mantém iguais o armazenamento do pipeline e o dos testes |
| Um teste de privacidade da vitrine garantia que nenhum identificador interno aparecia na resposta, mas usava endereços de imagem fictícios (`teste/fachada.svg`) e nunca pegaria um identificador no endereço | **Revisão do teste** ao trocar as imagens por imagens enviadas de verdade | O endereço da imagem deixou de levar o identificador do empreendimento, e o teste passou a usar imagens reais |
| Dois campos do formulário de contato tinham o **mesmo nome para leitores de tela** ("E-mail": o campo e a opção de retorno) | **Unitário** do formulário (Testing Library, por papel e rótulo) | As opções viraram "Por e-mail", "Por ligação" e "Pelo WhatsApp" |
| A guarda que exige rótulo em português para cada ação do histórico **não enxergava** as ações de contatos e passaria em verde sem os rótulos | **Revisão da guarda** ao criar o serviço novo | A guarda passou a reconhecer o prefixo, com teste de que ela acha as ações novas |
| Caracteres invisíveis foram parar **literalmente** num teste, quando a ferramenta de escrita converteu os escapes `\u200B` no próprio caractere | **Guarda de caracteres invisíveis** (Trojan Source) | Escapes em texto, conferidos byte a byte |
| Um teste de integração da lista de contatos só passava porque havia **menos de 20 contatos**: com o relógio fixo, o desempate era aleatório, e o contato podia cair na página 2 | **Rodada completa da integração**, depois de a matriz de perfis criar mais dados | O teste ganhou uma construtora só dele |
| Mover uma foto com posição negativa tiraria a última foto da galeria e a poria na frente (`splice(-1)` conta do fim) | **Unitário** da galeria, antes de a tela existir | A posição é conferida antes de mexer na lista |
| Um logo horizontal, o formato mais comum, sairia achatado num quadrado de 48 × 48 no topo do site | **Revisão da tela** antes do E2E | Altura fixa e largura pela proporção |
| O serviço de parceiros esperava do catálogo um campo (o identificador do empreendimento) que a ficha de gestão nunca devolveu: em produção, toda consulta falharia como "catálogo indisponível" | **Contrato (Pact)**, na verificação pelo catálogo | O serviço passou a usar o endereço curto do empreendimento, que não muda e é o que a vitrine já conhece; o painel também deixou de esperar o campo |
| Ligar o cache do pipeline faria as guardas do repositório reaproveitarem um resultado antigo: uma vitrine desatualizada passaria sem ser vista | **Análise antes de ligar o cache** | As guardas rodam sempre sem cache, e um **teste-guarda** confere todo pacote cujo teste lê arquivos de fora; a guarda passou por uma prova de sensibilidade, com três regras quebradas de propósito |
| O pipeline gastou 2.042 dos 2.000 minutos gratuitos de novembro e parou em 26/11; nenhum merge passou sem verificação | **Relatório de consumo do GitHub** e leitura dos jobs recusados | Cada versão do código passou a ser provada uma vez, sem tirar nenhum gate, e cada execução mostra o consumo do mês, com aviso a partir de 70% |
| Com o sexto bucket do projeto, o armazenamento voltou a não caber no disco pequeno: o mesmo defeito que já tinha derrubado o pipeline duas vezes | **Integração**, com disco limitado a 2 GB, antes de chegar ao pipeline | Volumes de 32 MB em todos os lugares; o teste falhava com 64 MB e passa com 32 MB |
| Um leitor de tela ouviria "Ver anúnciode Imobiliária…": o espaço antes do texto escondido se perdia | **Unitário** do componente, pelo nome acessível do link | O botão ganhou um rótulo acessível que começa pelo texto visível |
| O cache do Turborepo dava verde às guardas do repositório reaproveitando um resultado antigo: elas leem arquivos de fora do próprio pacote, que a chave do cache não considerava. Com um ADR novo e a vitrine desatualizada, o portão local passava | **Revisão** do resultado, rodando a guarda da vitrine sozinha | As guardas passaram a rodar sempre, sem cache, com um teste-guarda que falhava antes da correção |
| A importação de unidades passou a devolver um campo novo (os avisos), mas a documentação OpenAPI da API não o descrevia | **Integração**, com um teste novo que compara os campos documentados com os devolvidos | Campo documentado; o teste falhava antes |
| A economia de minutos aceitava como "último verde" uma execução do rascunho, que pula as camadas pesadas: um commit só de documentação depois de uma pirâmide vermelha poderia chegar à `main` sem integração, contrato e E2E | **Acompanhamento do pipeline** depois de um merge, investigando por que a base da mutação não foi promovida | Só uma execução que rodou e passou toda a pirâmide serve de referência; nove testes que falhavam antes da correção e uma prova de sensibilidade |
| Rodar o E2E no computador próprio **apagaria os dados do ambiente local** do dono do produto: os dois usavam o mesmo nome de projeto no Docker, e a limpeza do fim do job remove os volumes | **Análise antes de ligar o runner próprio** | O E2E do pipeline usa um projeto Docker só dele, confere as portas antes de subir e desmonta só o que criou; um **teste-guarda** impede a volta do nome compartilhado |
| O passo que guarda a base da mutação derrubaria o job sem nenhuma mensagem quando o último pacote da lista não tinha resultado: o teste do fim do laço falhava, e o modo estrito do bash encerrava o passo | **Execução local** do passo em bash, antes do primeiro pipeline | Laço reescrito e um **teste-guarda** que falhava com a forma antiga |
| Quatro imagens usadas nos testes de integração estavam **atrás das versões do ambiente real**: o robô de atualização mexia no arquivo do Docker Compose, mas não nas versões escritas no código dos testes. A integração testava um sistema diferente do que roda | **Guarda nova**, que compara toda imagem do Compose com as citadas no código, na primeira rodada | Versões alinhadas e a integração inteira (3.533 testes) rodada de novo; agora uma atualização do Compose só passa com os testes acompanhando |
| A primeira varredura de vulnerabilidades das imagens **reprovou todas as oito**: a imagem oficial do Node, mesmo a mais nova, vinha sem correções de segurança já publicadas do sistema operacional e com o npm, que trazia um `tar` vulnerável e não é usado para rodar o sistema | **Trivy** sobre as imagens construídas, antes do primeiro pipeline | Uma base de execução que aplica as correções e tira o npm, conferida por **teste-guarda**; a varredura passou a rodar no pipeline toda semana |
| O painel tinha uma política de segurança de conteúdo **só contra ser embutido em outro site**: scripts e estilos ficavam sem restrição, e o site aceitava imagens de qualquer endereço | **Ataque simulado** (OWASP ZAP) contra o sistema em containers, na primeira rodada | Política completa no painel, com uma chave nova a cada página para os scripts, e imagens só do armazenamento próprio; cada achado com teste de regressão |
| O primeiro rastreamento real mostrou a **busca do visitante** (`?city=Santos`) no nome de um registro do site: o Next põe o endereço inteiro ali, e o filtro de privacidade só limpava os campos de endereço | **Verificação de ponta a ponta** no sistema em containers, lendo o rastreamento no Tempo | O filtro passou a limpar o nome e todo texto que contenha um endereço; o teste de integração e a verificação no pipeline falham com o defeito de volta |
| Esta vitrine ficou quatro blocos sem atualização, porque dependia de alguém lembrar | **Revisão do dono do produto** | A revisão entrou no ritual de cada bloco, com teste-guarda e publicação automática no merge |

## Navegue pela vitrine

| Página | O que tem |
|---|---|
| [Arquitetura](arquitetura.md) | Microsserviços, um banco por serviço, eventos e o diagrama de containers |
| [Qualidade](qualidade.md) | Princípios, pirâmide, quality gates, isolamento entre clientes e matriz de riscos |
| [Amostras de testes](amostras-de-testes.md) | Um exemplo real de cada camada, com o que ele prova |
| [Decisões](decisoes.md) | As decisões de arquitetura mais importantes e o porquê |
| [Trabalho com IA](trabalho-com-ia.md) | Como conduzi o agente e as regras que impedem atalhos |
| [Linha do tempo](linha-do-tempo.md) | Cada bloco entregue, com a data e o destaque de qualidade |
| [Case: mutação no pipeline](cases/mutacao-no-ci.md) | Paramos uma entrega para o pipeline não parar, sem cortar testes |

## Tecnologias

TypeScript em tudo · Node 26 · pnpm + Turborepo · NestJS (Fastify) · Next.js · PostgreSQL + Prisma · RabbitMQ · Keycloak · Traefik · armazenamento S3 · Docker Compose · GitHub Actions.

Testes: Vitest, Testing Library, Testcontainers, Supertest, Pact, Playwright, axe-core, StrykerJS. Análise estática: ESLint, dependency-cruiser, gitleaks, Semgrep, Trivy.
