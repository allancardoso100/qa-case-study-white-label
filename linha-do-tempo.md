# Linha do tempo

[← Voltar ao início](README.md)

O projeto avança em **blocos**. Cada bloco segue o mesmo ritual: plano aprovado, branch, implementação, testes, relatório, pull request e merge só com o pipeline verde. Até 02/12/2026, cada merge esperou a minha aprovação; desde então, o agente faz o merge sozinho quando todos os gates estão verdes. Esta tabela ganha uma linha a cada bloco, e um teste no pipeline barra o pull request se ela ficar para trás.

| Bloco | Data | O que entregou | Destaque de qualidade |
|---|---|---|---|
| 00 | 16/11/2026 | Ambiente preparado: ferramentas instaladas e conferidas | Versões registradas no relatório, para reproduzir a máquina |
| 01 | 16/11/2026 | Arquitetura documentada: microsserviços, um banco por serviço, eventos | Primeiros ADRs, com alternativas e consequências |
| 02 | 16/11/2026 | Estratégia de testes | Pirâmide, quality gates e matriz de riscos definidos antes do código |
| 03 | 16/11/2026 | Monorepo, ferramentas de qualidade, infraestrutura local e pipeline | Quality gates no pipeline desde o primeiro pull request |
| 04 | 16/11/2026 | White Label ponta a ponta: duas construtoras, um código | Suíte `@isolamento`, que nunca entra em quarentena |
| 05 | 17/11/2026 | Catálogo de empreendimentos e portfólio no site | Defeito escapado da fase anterior encontrado e coberto por teste de regressão |
| 06 | 17/11/2026 | Login e permissões com Keycloak | O risco crítico da matriz (falha de permissão) ganhou um bloco só dele |
| 07A | 17/11/2026 | Fundação do cadastro: operador, usuários, auditoria e eventos | Auditoria obrigatória e eventos com outbox: o evento só sai se a transação gravou |
| 07B | 18/11/2026 | Painel com login e cadastro de construtoras | Painel como BFF, com os tokens só no servidor |
| 07C | 18/11/2026 | Equipe, empreendimentos e histórico no painel | Dois convites simultâneos ocupavam a última vaga duas vezes: pego na integração |
| VT | 18/11/2026 | Esta vitrine pública | Publicada como cópia, sem o histórico privado |
| 08A | 19/11/2026 | Catálogo para todos os segmentos, locação e edição | A mutação estourou o tempo no pipeline: um runner por pacote |
| 08B | 20/11/2026 | Busca, paginação e importação por planilha | Segredo que chegava vazio ao E2E só no pipeline virou teste-guarda |
| 09A | 21/11/2026 | Personalização do site: textos, identidade, publicação e histórico | Matriz perfil × ação × chave com 64 casos de isolamento e política de segurança de conteúdo |
| 09M | 21/11/2026 | Mutação no pipeline sob controle | De 14min29s para 7min37s, com os mesmos mutantes e 100%. [Ver o case](cases/mutacao-no-ci.md) |
| 09V | 24/11/2026 | Vitrine revista em todo bloco e publicada automaticamente | Teste-guarda da vitrine; o E2E semanal ganhou um job por navegador |
| 09B | 24/11/2026 | Envio seguro do logo, do ícone, da capa e da imagem de compartilhamento | Toda imagem refeita no servidor, sem a localização GPS; privada até publicar; ataques reais nos testes |
| 09C | 24/11/2026 | Fotos e plantas dos empreendimentos enviadas pelo painel | O espaço público espelha o que está no ar: ao despublicar, a foto sai do endereço público; teste de privacidade passou a usar imagens reais |
| 10A | 26/11/2026 | Parceiros e canais de venda: "Onde comprar ou alugar" na página do empreendimento | Os contratos entre serviços pegaram um campo que o catálogo nunca devolveu, antes de chegar à produção; contador de cliques sem dado pessoal e sem redirecionamento aberto |
| 10B | 01/12/2026 | Revisão de escopo: o parceiro não tem login e a plataforma não controla estoque | Remoção tratada como risco: cada teste removido listado com o motivo e mutação completa nos pacotes alterados; a revisão achou um falso verde do cache local e um campo da API sem documentação |
| 10E | 02/12/2026 | Esteira econômica: a mesma qualidade com menos minutos do GitHub Actions | O pipeline gastou 2.042 dos 2.000 minutos gratuitos de novembro e parou. Cada versão do código passou a ser provada uma vez, sem tirar nenhum gate: cache, caminho curto para a documentação, só os pacotes afetados em cada pull request, merge sem repetir o CI e um computador próprio para as camadas pesadas, com recuo automático para o GitHub. O consumo calculado pela esteira bateu com o relatório oficial: 2.043 contra 2.042 minutos |
| 11A | 02/12/2026 | Contatos com LGPD: o visitante deixa o contato no site com consentimento, e a construtora atende e exclui a pedido do titular | A exclusão é conferida varrendo todas as tabelas, logs e avisos são lidos pelos testes em busca de dado pessoal, e o operador da plataforma vê só quantidades; contra robôs, nada de CAPTCHA de terceiros. A revisão achou uma guarda que não enxergava o serviço novo e um teste que só passava por sorte na ordem dos dados |
| 11B | 04/12/2026 | Aviso por e-mail de contato novo, remoção automática no fim do prazo de guarda e exportação em planilha só pelo administrador | O e-mail não leva nenhum dado do visitante, a planilha neutraliza fórmulas maliciosas e a remoção diária roda numa instância só, com trava no banco. A revisão achou um aviso que voltaria à fila para sempre por causa de um endereço errado, e um teste instável revelou uma lentidão real: a planilha travava o serviço por quase um segundo a cada exportação |
| 12A | 05/12/2026 | O sistema inteiro em containers: os seis serviços, o painel e o site sobem com um comando | Guarda nova achou quatro imagens dos testes de integração atrás das versões do ambiente real; imagens enxutas, sem administrador e com o Node em versão fixa; teste de fumaça que entra no login do painel de dentro do container; o pipeline passou a provar as imagens (fumaça e Trivy), e a primeira varredura achou vulnerabilidades na imagem oficial do Node, corrigidas numa base de execução própria |
| 13A | 05/12/2026 | Ataque simulado no pipeline: o OWASP ZAP navega pelo site de uma construtora e pelo painel no ar, antes do merge | A primeira rodada achou a política de conteúdo do painel quase vazia e o site aceitando imagens de qualquer endereço; as duas foram corrigidas com teste de regressão. Exceção só com motivo escrito e presa ao lugar exato da resposta |
| 13B | 05/12/2026 | Rastreamento entre os serviços: uma busca no site aparece no Grafana como uma linha do tempo só, do site ao banco, e cada log leva o identificador do rastreamento | O primeiro rastreamento real mostrou a busca do visitante no nome de um registro do site, que o filtro de privacidade não olhava; o filtro passou a limpar todo texto com endereço, e o pipeline confere o rastreamento real a cada pull request |
