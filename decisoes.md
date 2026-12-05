# Decisões

[← Voltar ao início](README.md)

Toda decisão de arquitetura vira um **ADR** (registro de decisão de arquitetura): o contexto, as alternativas consideradas, a escolha, as consequências e como migrar no futuro. Em 05/12/2026 eram 46. Estas são as que mais mostram o raciocínio por trás da qualidade.

| ADR | Decisão | Por quê |
|---|---|---|
| 0007 | **Arquitetura hexagonal** em cada serviço | O domínio só conhece TypeScript puro. Regras de negócio são testadas em milissegundos, sem banco nem HTTP, e a mutação mede a força desses testes |
| 0012 | **Multi-tenant por domínio** | Trocar de marca é trocar dados, não código. O preço é o risco de vazamento entre clientes, e por isso toda tabela tem `tenant_id`, todo repositório filtra por ele e há teste que prova o isolamento |
| 0017 | **Uma ferramenta por camada da pirâmide** | Vitest e Testing Library no unitário, Testcontainers na integração, Pact no contrato, Playwright com axe no E2E e StrykerJS na mutação. Cada uma no papel em que é melhor |
| 0018 | **Qualidade e segurança estática a custo zero** | TypeScript estrito, ESLint, dependency-cruiser, gitleaks, Semgrep, Trivy e `pnpm audit`: o defeito é barrado antes de existir um teste para ele |
| 0019 | **GitHub Actions e trunk-based** | O pipeline roda lint, tipos, arquitetura, todas as camadas de teste e segurança em cada PR. Para caber nos 2.000 minutos gratuitos: só o que mudou roda, com cache e E2E apenas em PR |
| 0022 | **SeaweedFS como S3 local** | A imagem do MinIO usada antes deixou de estar disponível. O código não conhece o SeaweedFS: fala só a API S3 por uma porta da arquitetura, então trocar o armazenamento não muda nenhuma regra |
| 0023 | **TypeScript fixo na 6.0** | O ecossistema (typescript-eslint, dependency-cruiser, Next.js) ainda não suportava a 7. A decisão registra o gatilho de migração em vez de arriscar o CI quebrado |
| 0026 | **Construtora no token, editável só pelo administrador** | O próprio usuário não consegue trocar a construtora do token, e um teste de contrato contra um Keycloak real prova isso |
| 0027 | **Operador global com auditoria obrigatória e eventos com outbox** | Token com perfil de operador **e** construtora é recusado: nunca existe privilégio ambíguo. Cada ação do operador fica registrada, e o evento só sai se a transação gravou |
| 0028 | **Painel como BFF, com sessão no servidor** | O navegador recebe só um cookie HttpOnly. Os tokens ficam no servidor, com login por PKCE e proteção contra *open redirect* e CSRF |
| 0029 | **Limite de usuários conferido na hora, com falha fechada** | Se o serviço de construtoras não responder, o convite é recusado (503). O sistema nunca supõe "ilimitado". Sem vaga, a pessoa recebe a explicação em português (409) |
| 0030 | **Catálogo multissegmento com edição por versão** | Atributos próprios de cada segmento, venda e locação. Duas pessoas editando o mesmo empreendimento não se apagam: a versão antiga é recusada (409) |
| 0032 | **Personalização do site com rascunho e publicações imutáveis** | Nada vai ao ar sem publicar. Cada publicação é uma foto imutável, protegida por gatilho no banco, e restaurar uma versão cria um rascunho para revisar |
| 0033 | **Mutação incremental nos PRs, com completas** | O tempo da mutação caiu pela metade sem perder nenhum mutante. [Ver o case](cases/mutacao-no-ci.md) |
| 0034 | **Vitrine revista em todo bloco e publicada no merge** | Um teste no pipeline barra o PR com a vitrine atrasada, e a cópia pública sai automaticamente, depois do gitleaks |
| 0035 | **Imagens enviadas refeitas no servidor e privadas até publicar** | O formato é conferido pelo conteúdo, a "bomba de descompressão" é barrada antes de abrir a imagem, e cada tamanho sai como imagem nova, sem a localização GPS. A imagem só vai ao espaço público quando a construtora publica |
| 0036 | **Fotos e plantas: o espaço público espelha o que está no ar** | Envio e escolha separados, a escolha só aceita imagens do próprio empreendimento, e uma peça só copia ao publicar e retira ao despublicar: copiar antes de gravar, retirar depois |
| 0037 | **Parceiros e canais de venda: contador sem dado pessoal e sem trampolim** | O botão do parceiro passa por um contador no próprio site, que leva só ao destino gravado pela construtora: nunca a um endereço vindo da URL. A tabela de cliques não tem coluna para dado pessoal, e dois exclusivos ao mesmo tempo passam só um, por uma trava no banco testada em corrida |
| 0038 | **Esteira econômica: provar cada versão do código uma vez** | A cota gratuita de 2.000 minutos do GitHub Actions acabou em 26/11/2026. Em vez de rodar menos testes, a esteira passou a mudar onde, quando e quantas vezes cada verificação roda: reaproveita resultados de entradas idênticas, roda o caminho curto quando só a documentação muda e guarda o relatório completo para quando algo falha. Nenhum gate saiu |
| 0039 | **Revisão de escopo: parceiro sem login e plataforma sem controle de estoque** | O dono do produto revisou a ideia do projeto e o código acompanhou: saíram os perfis de parceiro e de corretor, o item "Portal de parceiros" do pacote e a situação das unidades. Uma remoção também é mudança de risco: cada teste removido foi listado com o motivo, e a mutação rodou completa nos pacotes alterados para provar que nenhuma regra que ainda vale foi junto |
| 0040 | **Contatos com LGPD: a construtora controla, a plataforma só conta** | O formulário do site grava o contato só com o consentimento, junto com a versão do aviso de privacidade que o visitante viu. A exclusão a pedido do titular apaga o dado pessoal de verdade, e um teste varre todas as tabelas depois. O operador da plataforma, que nas outras áreas pode tudo, aqui vê só quantidades: é a primeira exceção a essa regra, e ela é deliberada. Contra robôs, nada de CAPTCHA de terceiros: campo invisível, tempo mínimo e limite por visitante, sem guardar o endereço de rede |
| 0041 | **Esteira econômica, fases 2 e 3: só o que mudou, uma vez** | Cada pull request roda só os pacotes que a mudança afeta, mas as fronteiras que o filtro não enxerga (contratos entre serviços, jornadas E2E e regras de arquitetura) rodam sempre inteiras, e qualquer arquivo de configuração força tudo. O merge de uma branch atualizada não repete o pipeline: a esteira confere que o conteúdo é idêntico ao que já passou. As camadas pesadas podem rodar num computador próprio, com código de terceiros sempre fora dele e recuo automático para o GitHub |
| 0042 | **Merge pelo agente, só com todos os gates verdes** | Com a esteira madura, a aprovação a cada merge virou espera sem decisão nova. O dono do produto autorizou o agente a mesclar sozinho, com quatro condições conferidas a cada vez: CI e segurança verdes no último commit, job a job; branch em dia; relatório completo; e nenhum pedido para segurar. Decisões de produto, de escopo e de quality gate continuam com ele |
| 0044 | **O sistema inteiro em containers, testado nas mesmas imagens** | Um Dockerfile só, com a imagem final enxuta e sem administrador, e o Node em versão fixa, atualizada pelo robô de dependências. Uma guarda exige que os testes usem as mesmas versões de banco, mensageria e login do ambiente real: na primeira rodada, achou quatro divergências que ninguém tinha visto |
| 0045 | **Ataque simulado no pipeline, com exceção sempre justificada** | O OWASP ZAP navega pelo site de uma construtora fictícia e pelo painel, com o sistema em containers, e todo alerta de risco médio ou alto barra o merge. Uma exceção vale para um alerta, num lugar e com um trecho conhecido da resposta, sempre com o motivo escrito: a mesma falha em outra página continua barrando. A primeira rodada achou a política de conteúdo do painel quase vazia |
| 0046 | **Rastreamento entre os serviços, sem dado do visitante** | Uma busca no site passa por três serviços, e juntar os logs à mão não mostra onde a ação ficou lenta. O OpenTelemetry liga o rastreamento no arranque de cada serviço, sem mexer no código, e manda tudo ao Tempo, visto no Grafana. Um filtro na saída tira consultas, cabeçalhos, cookies e o IP do visitante, inclusive do nome dos registros, e o pipeline confere no rastreamento real que nada disso passou |

## O padrão de um ADR

Cada registro segue a mesma estrutura:

1. **Contexto:** o problema e as forças em jogo.
2. **Decisão:** o que foi escolhido, de forma verificável.
3. **Alternativas consideradas:** e por que foram descartadas.
4. **Consequências:** o que melhora, o que piora e os riscos novos.
5. **Migração futura:** como sair dessa escolha se o projeto crescer ou passar a ter orçamento.
