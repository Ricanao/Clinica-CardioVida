# CardioVida — Gestão de Clínica Cardiológica

Aplicativo web para apoiar a rotina de uma clínica cardiológica, com áreas para pacientes, agenda, prescrições, médicos, convênios, exames e indicadores de gestão.

## 1. Apresentação

O CardioVida centraliza tarefas administrativas e médicas de uma clínica cardiológica. A aplicação inclui controle de acesso por perfil e integração com serviços de backend da clínica via API Xano.

- **Público-alvo:** administração, secretaria e profissionais médicos da clínica.
- **Problema atendido:** organização de cadastros, agenda, prescrições e informações de gestão em uma aplicação web.
- **Tecnologias identificadas:** Python, Reflex, HTTPX, python-dotenv e API Xano.
- **Versões declaradas no projeto:** Python 3.10 ou superior e Reflex 0.9.11.

## 2. Perfis de usuários

| Perfil | Acesso identificado |
|---|---|
| Administrador | Painel, pacientes, agendamentos, prescrições, médicos, convênios e exames. Pode gerenciar agenda e cadastros administrativos. |
| Secretaria | Pacientes, agendamentos e prescrições. Pode gerenciar agendamentos e consultar prescrições para envio por e-mail. |
| Médico | Agendamentos e prescrições. Consulta a agenda e pode criar prescrições; não gerencia agendamentos. |

As permissões são controladas pelo perfil devolvido pelo serviço de autenticação. A tela inicial após o login varia conforme o perfil.

## 3. Funcionalidades

- Login por e-mail e senha, opção “Lembrar-me”, exibição ou ocultação de senha e recuperação de acesso.
- Controle de sessão e de acesso às telas por perfil.
- **Painel:** indicadores por período, atendimentos, exames, faturamento, novos pacientes, laudos, repasses, faturamento por convênio e pagamentos pendentes. Há opções de exportação CSV e PDF.
- **Pacientes:** busca, listagem, cadastro e remoção.
- **Agenda médica:** visualizações por dia, semana e mês; navegação entre períodos; busca; criação, edição e remoção de agendamentos.
- **Prescrições:** criação pelo médico, consulta por paciente e envio de documentos por e-mail pela secretaria.
- **Médicos:** busca, cadastro e ativação ou desativação.
- **Convênios:** busca, cadastro, edição e exclusão.
- **Catálogo de exames:** busca, cadastro, edição e status do exame.

## 4. Manual de utilização

### Entrar no sistema

1. Informe o e-mail e a senha da conta fornecida para o seu perfil.
2. Se desejar manter a sessão lembrada no navegador, marque **Lembrar-me**.
3. Selecione **Entrar**. A aplicação abre a página inicial permitida para o perfil.
4. Para encerrar a sessão, selecione **Sair**.

**Resultado esperado:** acesso à área correspondente ao perfil autenticado. O sistema pode redirecionar para a tela inicial do perfil se for informada uma rota não permitida.

### Administrador

1. Acesse **Início** para ver os indicadores.
2. Ajuste as datas inicial e final e selecione **Aplicar período** para atualizar o painel.
3. Use **Exportar CSV** ou **Exportar PDF** para gerar o relatório exibido.
4. Em **Pacientes**, use a busca ou selecione **Novo Paciente**. Preencha nome, e-mail, CPF e data de nascimento; telefone e carteirinha do convênio são opcionais. Selecione **Salvar**.
5. Em **Agendamentos**, escolha a visualização e o período. Para incluir um atendimento, selecione **Novo Agendamento** e informe paciente, médico, data e horário. Status, pagamento, exame, forma de pagamento e observações completam o formulário conforme o caso.
6. Em **Médicos**, cadastre nome e CRM; especialidade é opcional. Use a ação da lista para ativar ou desativar um médico.
7. Em **Convênio**, cadastre nome, código e desconto percentual. A lista também oferece edição e exclusão.
8. Em **Exames**, informe nome, tipo, valor de repasse, duração, prazo do resultado e status.
9. Em **Prescrições**, consulte a lista e filtre por paciente quando os dados estiverem disponíveis.

### Secretaria

1. Em **Pacientes**, consulte a lista ou use a busca.
2. Em **Agendamentos**, escolha o período ou a visualização e use a busca para localizar atendimentos.
3. Para incluir um agendamento, selecione **Novo Agendamento**, informe os campos obrigatórios e selecione **Criar agendamento**.
4. Em **Prescrições**, consulte os documentos disponíveis e filtre por paciente. Quando houver uma prescrição, use a ação de envio por e-mail oferecida pela tela.

**Resultado esperado:** o agendamento é enviado ao serviço da clínica; as prescrições disponíveis podem ser consultadas e enviadas. Essas operações dependem da comunicação com o backend.

### Médico

1. Em **Agendamentos**, escolha dia, semana ou mês e navegue até o período desejado.
2. Use a busca para localizar um atendimento.
3. Em **Prescrições**, selecione um paciente disponível.
4. Escolha o tipo de documento: prescrição médica, receita médica ou atestado médico.
5. Preencha o campo **Conteúdo** e salve a prescrição quando o formulário estiver habilitado.

**Resultado esperado:** a prescrição fica vinculada ao paciente e, conforme a orientação exibida na aplicação, a secretaria poderá consultar o histórico e enviar o documento.

### Capturas de tela

Coloque as imagens do projeto na pasta `docs/screenshots/` com estes nomes:

- `login.png` — captura da tela de login.
- `painel.png` — captura do painel do administrador.
- `agenda.png` — captura da agenda médica.

![Tela de login do CardioVida](docs/screenshots/login.png)

![Painel do CardioVida](docs/screenshots/painel.png)

![Agenda médica do CardioVida](docs/screenshots/agenda.png)

## 5. Exemplos de utilização

Os exemplos abaixo descrevem fluxos sem usar dados reais de pacientes.

- **Recepção:** a secretaria localiza um paciente cadastrado, seleciona um médico, escolhe data e horário e registra o atendimento.
- **Consulta médica:** o médico consulta a agenda e, quando houver paciente disponível, escolhe o tipo de documento e registra o conteúdo da prescrição.
- **Envio de documento:** a secretaria localiza a prescrição do paciente e solicita o envio por e-mail, se o documento estiver carregado e a integração estiver funcionando.
- **Gestão:** o administrador define um período no painel, acompanha os indicadores e exporta o relatório em CSV ou PDF.

Não documente cadastros reais de pacientes como dados de demonstração. Use dados fictícios somente em um ambiente de teste autorizado.

## 6. Limitações conhecidas

Na análise da versão local, em 26/11/2026:

- O formulário de agendamento informou que não havia pacientes nem médicos disponíveis para seleção, embora a tela de pacientes mostrasse registros. Não foi possível concluir nem testar o salvamento do agendamento.
- As telas de prescrições do administrador e da secretaria falharam ao carregar dados, apresentando uma mensagem genérica de erro do serviço.
- No perfil médico, a tela permitiu visualizar o formulário de nova prescrição, mas não foi possível selecionar um paciente nem habilitar o salvamento.
- O endereço de produção e o deploy publicado não foram confirmados.
- As operações de criação, edição, exclusão e envio dependem do backend Xano e não foram executadas durante esta análise.
- A configuração efetiva do ambiente e os valores secretos não foram verificados.

A disponibilidade dessas funções pode mudar conforme o backend e os dados configurados.

### Segurança

Antes de publicar o repositório, revise o README existente e o histórico do Git: foi encontrado nele um endereço de API com um possível token embutido. Se o token estiver ativo, revogue-o no serviço correspondente e remova-o do repositório e do histórico antes de compartilhar publicamente.
