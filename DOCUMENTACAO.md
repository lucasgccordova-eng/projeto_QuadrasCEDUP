# Documentação do Projeto — Quadra Search

Documento organizado conforme o checklist de apresentação do projeto.

## 1. Business Model Canvas

Conteúdo do Business Model Canvas do grupo (arquivo `Business_Model_Canvas_Quadra_Search.pdf`). Os trechos marcados como “com base no sistema” descrevem o que o protótipo já faz.

| Bloco | Conteúdo |
| --- | --- |
| Segmentos de clientes | Com base no sistema: jogadores que procuram quadras esportivas em Lages/SC e gestores (donos ou responsáveis) que administram quadras. Detalhando: jogadores amadores de 15 a 40 anos de futebol, society, vôlei de areia e outros esportes; gestores e donos de quadras que ainda agendam por telefone ou rede social. É um mercado de dois lados, que começa só em Lages para ganhar densidade. |
| Proposta de valor | Com base no sistema: para o jogador, encontrar, comparar e reservar quadras em um só lugar, dividir o valor com os amigos e avaliar as quadras; para o gestor, divulgar as quadras, controlar a agenda, aprovar reservas e acompanhar ocupação e recebimentos, com cupons para preencher horários ociosos. Na prática, acaba com a reserva por telefone e rede social, sem padrão. |
| Canais | Com base no sistema: o próprio aplicativo e o compartilhamento de convites e cupons pelo WhatsApp. Divulgação: WhatsApp e Instagram, cartaz com QR code nas quadras parceiras e boca a boca nos grupos de jogo. |
| Relacionamento com clientes | Com base no sistema: notificações de reserva dentro do app, avaliações por estrelas e favoritos. Também: autoatendimento pelo app, contato direto por WhatsApp e suporte ao gestor no cadastro das quadras. |
| Fontes de receita | Comissão por reserva paga pelo app (futuro, com Pix integrado); destaque pago na busca para as quadras; plano premium do gestor (painel avançado e relatórios); mensalidade para quadras com muitas reservas recorrentes. |
| Recursos principais | App em Python/Flet com banco SQLite; equipe: Kevin, Lucas e Pablo; base de quadras, reservas e avaliações; marca e identidade visual. |
| Atividades principais | Desenvolver e manter o app; atrair e cadastrar quadras parceiras; gerenciar reservas, agendas e notificações; moderar avaliações e dar suporte; divulgação local. |
| Parcerias principais | Donos e gestores de quadras de Lages; provedor de pagamento Pix (fase futura); Google Maps (localização das quadras); comércios esportivos locais (futuro). |
| Estrutura de custos | Hospedagem e banco de dados online (fase de publicação); domínio e manutenção do sistema; taxas do provedor de pagamento (futuro); marketing local e materiais de divulgação; horas de desenvolvimento, suporte e manutenção. |

## 2. Nome do projeto e integrantes

- **Nome do projeto:** Quadra Search
- **Instituição:** CEDUP Renato Ramos da Silva — curso Técnico em Desenvolvimento de Sistemas
- **Integrantes:** Kevin, Lucas e Pablo, alunos do terceiro semestre do curso.
- **Divisão de papéis:** Kevin ficou com a visão de produto, modelo de negócio, UX e gestão do projeto (concepção inicial, regras de negócio, prototipagem e Canvas); Lucas, com a arquitetura do sistema, o banco de dados SQLite, os testes e a demonstração técnica; Pablo, com a identidade visual, a validação funcional e a operação da demonstração.

## 3. Tema e problema identificado

**Tema:** marketplace de quadras esportivas para Lages/SC, um “iFood de quadras”, onde jogadores encontram espaços, consultam horários e combinam partidas, e gestores divulgam e administram as próprias quadras.

**Problema identificado:** hoje, em Lages, reservar uma quadra depende de ligar ou mandar mensagem no WhatsApp e esperar alguém responder. Isso gera falta de transparência nos horários livres e nos preços, além de conflitos de agenda e horários ociosos para os donos dos espaços.

## 4. Justificativa

O sistema foi desenvolvido para centralizar a busca e a reserva de quadras em um só ambiente, reduzindo atritos operacionais para jogadores e gestores. O jogador encontra a quadra, vê os horários livres e reserva em poucos toques, com avaliações, favoritos e o racha do valor por pessoa; o gestor ganha uma agenda digital, controle das reservas e um painel com faturamento e ocupação, além de mais visibilidade para a quadra. Como é um mercado de dois lados, o projeto começa focado em Lages.

## 5. Público-alvo

Com base no sistema, o aplicativo atende dois perfis de usuário:

- **Jogadores:** pessoas que querem encontrar e reservar quadras em Lages/SC, combinar partidas e dividir o valor com outras pessoas.
- **Gestores:** responsáveis por quadras esportivas que querem divulgar o espaço, organizar a agenda e acompanhar as reservas.

Detalhando o público (conforme o Business Model Canvas):

- Jogadores amadores de 15 a 40 anos que praticam futebol, society, futsal, vôlei de areia e outros esportes em Lages.
- Gestores e donos de quadras que ainda agendam por telefone ou rede social e precisam organizar suas grades de horários.
- O lançamento começa só em Lages, para ganhar densidade dos dois lados do mercado.

## 6. Solução proposta

O Quadra Search é um aplicativo feito em Python com Flet que funciona no computador e no navegador. Ele reúne em um só lugar a busca, a reserva e a gestão de quadras.

### Para jogadores

- Criar conta, entrar e manter o perfil em **Meu perfil** (foto, nome, WhatsApp e números de uso).
- Buscar quadras por texto, filtrar por categoria, disponibilidade, horário, comodidades e favoritas, e ordenar por preço, avaliação e disponibilidade.
- Ver detalhes da quadra, fotos, comodidades, endereço no Google Maps e avaliações.
- Solicitar uma reserva e usar cupons de desconto dos horários promocionais.
- **Rachar o valor** da reserva convidando jogadores pelo app ou enviando um link pelo WhatsApp.
- **Pagar a própria parte do racha** por Pix ou cartão de teste (pagamento simulado, sem cobrança real), com comprovante e estorno automático em caso de cancelamento.
- Acompanhar reservas e notificações e cancelar conforme a regra de antecedência de 2 horas para reservas aceitas.
- **Avaliar a quadra com 1 a 5 estrelas**: somente quem já jogou nela, uma avaliação por quadra, que pode ser alterada depois.

### Para gestores

- Cadastrar e editar as próprias quadras, com até 6 fotos enviadas do aparelho.
- Ver somente as próprias quadras: as quadras de outros gestores não aparecem na lista nem nos detalhes (só jogadores veem todas).
- Definir preço, categorias, comodidades, horário de funcionamento, duração dos horários e aprovação manual ou automática.
- Aprovar ou recusar pedidos e conversar com o jogador pelo WhatsApp.
- **Agenda:** selecionar vários horários e bloquear (manutenção ou uso próprio) ou liberar de uma vez, ou bloquear uma faixa longa.
- **Dashboard:** valor recebido e a receber, faturamento, ocupação, ticket médio, gráfico de recebimentos, mapa de calor dos horários mais usados e lista de horários ociosos.
- **Cupons de desconto** para horários ociosos (5% a 50%, com validade e limite de usos), com aviso aos jogadores interessados.
- Excluir uma quadra, cancelando as reservas futuras e preservando o histórico.

## 7. Identidade visual

O aplicativo usa **tema escuro** com componentes **Material 3** do Flet. As cores estão centralizadas em `ui/tema.py`:

O tema escuro foi escolhido para dar conforto visual, combinado com o laranja como cor de destaque e o ícone de bola de futebol, para transmitir energia esportiva e manter a leitura limpa.

| Uso | Nome no código | Cor |
| --- | --- | --- |
| Fundo da tela | `FUNDO` | `#121212` |
| Cartões | `SUPERFICIE` | `#1E1E1E` |
| Cartões em destaque | `SUPERFICIE_ELEVADA` | `#282828` |
| Bordas | `BORDA` | `#333333` |
| Texto principal | `TEXTO` | `#F5F5F5` |
| Texto secundário | `TEXTO_SUAVE` | `#A7A7A7` |
| Ações e destaque (cor principal) | `LARANJA` | `#F57C00` |
| Disponível e sucesso | `VERDE` | `#2E9E5B` |
| Pendências | `AMBAR` | `#E6A23C` |
| Erros e exclusões | `VERMELHO_SUAVE` | `#E57373` |

- **Fonte:** não há fonte personalizada; o app usa a fonte padrão do Flet. Tamanhos padronizados: 27 (título da tela), 18 (título de cartão), 14 (texto) e 12 (legenda).
- **Elementos gráficos:** ícone de bola de futebol (laranja) na tela de entrada, ícones do Material para comodidades e ações, cartões com cantos arredondados (16 px) e áreas de toque de no mínimo 44 px.

## 8. Linguagens, frameworks e ferramentas

| Item | Uso no projeto |
| --- | --- |
| Python 3.10 ou superior | Linguagem de todo o sistema |
| Flet 1.1 ou superior (até 1.x) | Interface (telas, navegação e componentes), no computador e no navegador |
| SQLite (módulo `sqlite3` do Python) | Banco de dados local |
| `tzdata` | Fuso horário de Lages (America/Sao_Paulo), que o Windows não traz |
| pytest | Testes automatizados |
| Git e GitHub | Versionamento e repositório remoto |
| VS Code | Editor de código |
| Claude Code | Assistente de IA usado no desenvolvimento |
| Figma | Ferramenta de design |

## 9. Estrutura do front-end e do back-end

O projeto é um aplicativo **único em Python**: a interface e as regras rodam no mesmo programa, sem uma API separada. A divisão é feita por camadas:

| Camada | Arquivos | Responsabilidade |
| --- | --- | --- |
| Inicialização | `main.py` | Inicia o banco e abre o app no Flet |
| Navegação e sessão | `rotas.py`, `contexto.py` | Decidem qual tela abrir para cada perfil, guardam o usuário logado e as ações comuns (avisos, diálogos, sair) |
| Front-end (telas) | `telas/` | Login, busca, quadra, minhas reservas, racha, perfil, notificações, painel do gestor, agenda, dashboard e formulário de quadra |
| Front-end (componentes) | `ui/tema.py`, `ui/componentes.py`, `ui/galeria_fotos.py` | Cores, medidas, cartões, estrelas, abas, seletor de fotos e formatadores reutilizados |
| Back-end (regras e dados) | `database.py` | Tabelas, migrações e todas as regras de negócio (reservas, racha, pagamentos, cupons, avaliações, bloqueios, dashboard) |
| Arquivos enviados | `armazenamento.py`, `assets/uploads/` | Validação e gravação das fotos |

Rotas principais:

| Perfil | Rotas |
| --- | --- |
| Jogador | `/home`, `/quadra/<id>`, `/minhas-reservas`, `/racha/<código>`, `/perfil`, `/notificacoes` |
| Gestor | `/gestor`, `/dashboard`, `/agenda/<id>`, `/cadastrar`, `/editar-quadra/<id>`, `/quadra/<id>`, `/home`, `/notificacoes` |

## 10. Demonstração do sistema

O passo a passo da demonstração está em [`ROTEIRO_DEMO.md`](ROTEIRO_DEMO.md). Contas de demonstração criadas automaticamente em um banco novo:

| Perfil | Usuário | Senha |
| --- | --- | --- |
| Gestor (Arena Coral, Quadra Centro, Complexo Universitário) | `gestor` | `gestor1` |
| Gestor (Estação Esportiva Conta Dinheiro, Arena Santa Helena, Espaço Sagrado) | `gestor2` | `gestor2` |
| Jogador | `jogador` | `jogador1` |

Para iniciar: `python -m pip install -r requirements.txt` e depois `python main.py`.

## 11. Integração com o banco de dados

O sistema usa **SQLite**, gravado no arquivo `quadras.db` (o caminho pode ser trocado pela variável `QUADRA_DB_PATH`). As tabelas e as migrações são criadas automaticamente ao iniciar o app, em `inicializar_banco()`.

| Tabela | O que guarda |
| --- | --- |
| `usuarios` | Contas de jogadores e gestores (senha com salt e PBKDF2-HMAC-SHA256) |
| `quadras` | Dados de cada quadra e de quem a administra |
| `fotos_quadra` | Fotos adicionais das quadras |
| `horarios` | Grade de horários dos próximos 14 dias (e dos últimos 30, para a ocupação) |
| `reservas` | Pedidos e reservas, com valor, cupom, desconto e código do racha |
| `racha_participantes` | Quem foi convidado ou entrou em cada racha |
| `pagamentos_racha` | Pagamentos simulados de cada participante |
| `pagamentos` | Base para uma futura integração de pagamento |
| `cupons` | Cupons de desconto por quadra e faixa de horário |
| `avaliacoes` | Notas de 1 a 5 e comentários (uma por jogador em cada quadra) |
| `favoritos` | Quadras favoritas de cada jogador |
| `bloqueios` | Faixas bloqueadas pelo gestor |
| `notificacoes` | Avisos enviados aos usuários |

Regras garantidas pelo próprio banco: um horário não pode ter duas reservas ativas, o código do racha é único, cada jogador tem no máximo uma avaliação por quadra, notas vão de 1 a 5 e cupons de 5% a 50%. As operações que alteram várias tabelas rodam em transação (`BEGIN IMMEDIATE`), para que duas pessoas não reservem o mesmo horário ao mesmo tempo. O diagrama completo do modelo de dados está no [`README.md`](README.md).

## 12. Ambiente de hospedagem e execução

Atualmente o sistema é executado **localmente (on-premise)**: o aplicativo e o banco SQLite ficam no computador onde ele é iniciado, e as fotos enviadas ficam na pasta `assets/uploads`.

O sistema já está preparado, por variável de ambiente, para publicação web, e o grupo prevê migrar o banco e o armazenamento de imagens para a nuvem no futuro. Todo o histórico de desenvolvimento e as branches da equipe estão públicos no GitHub.

## 13. Versionamento

O projeto usa **Git**, com repositórios no **GitHub**:

- Repositório original: `https://github.com/kevinguapiano/projeto_QuadrasCEDUP`
- Repositório oficial do grupo (fork com as atualizações mais recentes): `https://github.com/lucasgccordova-eng/projeto_QuadrasCEDUP`

Histórico de commits:

| Data | Autor | Descrição |
| --- | --- | --- |
| 30/10/2026 | kevinguapiano | Initial commit |
| 30/10/2026 | kevinguapiano | Atualização README.md |
| 30/10/2026 | kevinguapiano | Update README.md |
| 30/10/2026 | Kevin_Home | Código adicionado ao repositório |
| 02/12/2026 | Lucas_Cordova | Primeira att do projeto |
| 03/12/2026 | Lucas_Cordova | Upload de fotos, perfil do jogador, racha e correções gerais |
| 03/12/2026 | Lucas_Cordova | Pagamento simulado do racha, avaliação por estrelas, agenda e dashboard do gestor |
| 04/12/2026 | Lucas_Cordova | Simplifica o código: remove duplicações e funções sem uso |
| 04/12/2026 | Lucas_Cordova | Documentação do projeto conforme o checklist de apresentação |
| 04/12/2026 | Lucas_Cordova | Gestor vê apenas as próprias quadras; jogador vê todas |

O trabalho novo foi feito em branches (`melhorias-fotos-perfil-racha`, `pagamento-avaliacao-dashboard`, `limpeza-e-documentacao` e `gestor-ve-so-proprias-quadras`) e depois incorporado ao `main`.

Os commits do histórico são de Kevin e Lucas. O Pablo atuou na validação funcional, na identidade visual e na apresentação.

## 14. Link de acesso

- Código-fonte: `https://github.com/lucasgccordova-eng/projeto_QuadrasCEDUP`
- O sistema ainda não foi publicado; hoje o app roda apenas localmente.

## 15. Testes realizados

**Testes automatizados (pytest):** 57 testes em 9 arquivos na pasta `tests/`. Cada teste usa um banco SQLite temporário e um relógio fixo, então não altera o banco real e sempre dá o mesmo resultado. Para rodar: `pytest -q`.

| Arquivo | O que verifica |
| --- | --- |
| `test_reservas.py` | Dois jogadores no mesmo horário, recusa e aceite, regra de cancelamento de 2 horas, horário que já passou e um gestor mexendo na quadra de outro |
| `test_confirmacao_automatica.py` | Quadras que confirmam a reserva sem o gestor |
| `test_bloqueios.py` | Bloqueio que respeita reservas ativas e desbloqueio que libera os horários |
| `test_racha.py` | Valor por pessoa conforme o número de jogadores |
| `test_racha_perfil_fotos.py` | Validação das fotos enviadas, cadastro de quadra, perfil do jogador, convites e regras do racha |
| `test_pagamento_cupom_dashboard.py` | Pagamento simulado, estorno, cupons, bloqueio de vários horários e dashboard |
| `test_avaliacoes.py`, `test_avaliacao_quadra.py` | Quem pode avaliar, edição da nota e média da quadra |
| `test_correcoes.py` | Grade até a meia-noite, pedidos que expiram, exclusão de quadra, senha, tipo de conta, ocupação e gestor que vê só as próprias quadras |

**Testes manuais:** além dos testes automatizados, o grupo fez testes manuais nos fluxos de jogador e de gestor. Os casos de teste foram documentados no padrão de QA (ID, objetivo, pré-condições, dados de teste, passos, resultado esperado e obtido, status, prioridade, severidade, ambiente e evidências); o detalhamento completo está no arquivo `Casos_de_Teste_Detalhados_-_Quadra_Search.pdf`.

| ID | Caso de teste | Resultado esperado | Status |
| --- | --- | --- | --- |
| CT-002 | Jogador solicita reserva de um horário livre (quadra Arena, segunda 26/05 às 19:00), conferindo o resumo "Selecionado: Seg (26/05) às 19:00" antes de enviar | Pedido gravado no banco com status Pendente e mensagem em verde: "Solicitação enviada! Aguardando confirmação do gestor." | Passou (prioridade alta, severidade alta) |
| CT-003 | Cadastro de novo usuário (Carlos Eduardo, usuário carlosedu, tipo Jogador) e bloqueio de nome de usuário repetido | Conta gravada na tabela `usuarios`, mensagem em verde "Conta cadastrada com sucesso!" e formulário limpo; nome de usuário repetido é recusado | Passou (prioridade alta, severidade crítica) |

Ambiente dos testes manuais: Python 3.11, Flet, SQLite3 e Windows 11. Evidências: captura de tela da mensagem de sucesso e consulta ao banco confirmando o registro gravado.

Não foram feitos testes com usuários reais.

## 16. Principais dificuldades

- Conciliar os horários livres dos integrantes da equipe.
- Manter uma comunicação assertiva entre os integrantes.
- Controlar o excesso de brainstorming no início do projeto, quando surgiram muitas ideias paralelas.

## 17. Aprendizados

- Uso de metodologias ágeis para priorizar o escopo e superar o excesso de ideias.
- Benchmarking de UX/UI para construir telas objetivas e centradas no usuário.

## 18. Limitações e melhorias futuras

**Limitações atuais:**

- O banco é um arquivo SQLite local: os dados não são compartilhados entre computadores.
- O pagamento do racha é apenas simulado; não há cobrança, Pix ou cartão reais.
- O valor “recebido” do dashboard soma só os pagamentos simulados de racha.
- A grade cobre os próximos 14 dias, com o mesmo horário todos os dias (sem horário por dia da semana ou feriados), e termina no máximo à meia-noite.
- Cada cupom vale para uma quadra e uma faixa de horário.
- As fotos enviadas ficam no disco do computador que roda o app.
- Os links de racha só funcionam para outras pessoas se o app estiver publicado (variável `QUADRA_URL_PUBLICA`).
- As contas de demonstração têm senhas simples e públicas.

**Sugestões de melhorias** (necessárias para uma versão pública):

- Banco de dados central e hospedagem do aplicativo.
- Integração com um meio de pagamento real, com tratamento de falhas e reembolsos.
- Armazenamento de fotos em nuvem.
- Horários diferentes por dia da semana e feriados.
- Ampliar as regras de agenda e de notificações.
