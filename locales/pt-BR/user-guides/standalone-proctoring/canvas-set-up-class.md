---
title: "Configurar uma turma a partir do Canvas"
description: "Abra um módulo do Canvas, configure a turma no Examina, publique o link e confira o que os alunos veem."
translation_source: user-guides/standalone-proctoring/canvas-set-up-class.md
translation_source_sha256: 5a03c85c8da230b4c7a2a3f7675d536726076cf96f61b43e301e979ff7208230
---

# Configurar uma turma a partir do Canvas

Crie uma turma do Examina no módulo do Canvas em que os alunos vão encontrá-la. Neste exemplo, você adiciona a **Sala Norte** à **Oficina de comunicação com clientes**, depois de duas atividades de preparação. Crie outro link para a **Sala Sul** se as duas salas estiverem no mesmo curso.

## Antes de começar

- No Canvas, use uma conta de professor com permissão para gerenciar o módulo de destino e publicar seus itens.
- No Examina, use uma conta raiz ou de administrador com e-mail verificado e permissão para gerenciar turmas com fiscalização independente na organização responsável pelo registro ativo do Canvas. Mantenha a sessão aberta ou tenha a conta à mão para entrar quando o Examina abrir em outra aba.
- Peça à administração do LMS que confirme se a [integração do Canvas via LTI 1.3](../../integrations/canvas-lms.md) inclui a opção de vinculação direta para turmas do Examina no menu do módulo, abre o link dos alunos em uma nova janela e compartilha os nomes deles. Para fazer a chamada, habilite o serviço de nomes e funções (NRPS) na ferramenta do Canvas e no registro do Examina.

Selecione uma captura para abri-la em tamanho real. As imagens do Canvas mostram um curso local com um item de exemplo preparado para as etapas de publicação. As do Examina mostram a interface do aplicativo com dados fictícios. O nome da opção é configurado no Canvas e aparece em inglês neste exemplo.

## 1. Abra o módulo de destino no Canvas

Abra o curso em **Cursos** e selecione **Módulos** na navegação do curso. Encontre **Como responder a um cliente**, que já inclui **Leia a solicitação do cliente** e **Prepare uma resposta**.

[![Menu Cursos do Canvas com a Oficina de comunicação com clientes](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)

[![Página Módulos do Canvas com a solicitação do cliente, a preparação da resposta e o botão de opções](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)

Abra o menu de três pontos do módulo. Se o Canvas agrupar as ferramentas em **Aplicativos externos...**, selecione essa opção para abrir a lista de aplicativos.

[![Menu do módulo do Canvas com a opção de aplicativos externos](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)

Escolha **Create Examina classroom**. A administração do Canvas pode ter dado outro nome a essa opção. Se ela não aparecer, peça a confirmação de que a opção está configurada e o aplicativo está disponível no curso.

[![Menu de opções do módulo do Canvas com a opção de criar uma turma do Examina](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)

## 2. Abra o Examina com a conta autorizada

Escolha **Abrir a configuração da turma** na janela do Examina. A configuração abre em outra aba. Mantenha a janela do Canvas aberta enquanto trabalha no Examina.

[![Janela do Examina com Abrir a configuração da turma e a instrução de manter a janela aberta](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)

[![Janela do Examina aguardando a conclusão da configuração na nova aba](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)

Se o Examina pedir que você entre, use a conta autorizada na organização responsável pelo registro. Se o acesso for negado, confira a conta e a organização e abra a opção de novo no módulo de destino.

[![Formulário de login do Examina para a conta de administrador da organização](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)

## 3. Defina o horário, os requisitos e a fiscalização

Em **Detalhes da turma**, preencha **Nome da turma**, **Início**, **Término** e **Fuso horário**. Escolha o fuso da turma. Os convites e relatórios mostram o horário nesse fuso.

Em **Configurações da turma**, aplique os requisitos combinados de câmera, compartilhamento de tela e verificação de identidade com o Rightful. Deixe o endereço da atividade externa em branco se a turma não tiver uma atividade separada.

[![Formulário do Examina com nome, horário, fuso e configurações da turma](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)

Se estiverem disponíveis, confira **Política de revisão da participação**, **Rubrica de avaliação** e **Equipe de fiscalização**. Aplique as regras da organização e selecione quem vai fiscalizar a sala no Examina. O acesso de professores é concedido por um convite separado. Se usar **Modelos de turma**, escolha **Aplicar modelo** antes de conferir as configurações desta sala.

[![Formulário do Examina com política de revisão, rubrica e equipe de fiscalização](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)

Escolha **Criar turma e adicionar link**. Aguarde a mensagem que confirma que a turma está pronta.

[![Formulário do Examina com o botão Criar turma e adicionar link](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)

[![Mensagem do Examina confirmando que a turma está pronta e indicando o retorno ao curso](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)

Se o Examina mostrar **Tentar configurar novamente**, use essa opção na mesma aba. O Examina mantém a turma salva enquanto tenta concluir a preparação.

[![Tela do Examina com o botão Tentar configurar novamente](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)

## 4. Confira o item adicionado e publique-o no Canvas

Volte à aba original do Canvas. A janela devolve o link ao módulo de origem. Verifique se o novo item tem o nome correto. Se ele não aparecer, confira a janela original e atualize **Módulos** antes de iniciar outra configuração.

Use o controle de publicação ao lado do item da turma. Confirme a publicação do item e verifique se o módulo e o curso estão publicados e disponíveis para os alunos previstos. Por padrão, o link da turma não gera nota.

[![Item de exemplo não publicado com o controle de publicação do Canvas](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)

[![O mesmo item marcado como publicado no Canvas](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)

## 5. Verifique o acesso dos alunos

Em outra sessão do navegador, entre com a conta de um aluno de teste matriculado. Abra o curso e vá para **Módulos**. Selecione o item da turma. Se o Canvas pedir, escolha **Carregar Sala Norte em uma nova janela**. Em seguida, confirme o nome da turma e o horário exibidos no Examina. Dependendo da configuração, o aluno verá etapas de consentimento, identidade ou verificação do dispositivo antes de entrar.

Se o Examina abrir em outro idioma, use o seletor de idioma no rodapé.

[![Página Módulos do Canvas para um aluno matriculado, com o link publicado](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)

[![Link publicado no navegador móvel de um aluno](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)

[![Página de abertura do link no Canvas com Carregar Sala Norte em uma nova janela](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)

[![Tela de entrada do Examina com nome da turma, horário e etapa de consentimento](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)

[![Tela de entrada do Examina em um navegador móvel com nome da turma e etapa de consentimento](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)

Se o item não aparecer, confira a publicação do curso, do módulo e do item, a matrícula do aluno e as restrições do módulo. Se o link aparecer mas abrir a sala errada ou falhar, peça à administração do LMS que verifique a associação entre o curso e o registro.

[Confira como o aluno entra na turma e confirma a identidade](rightful-join-class.md).

[Defina os alunos esperados em cada sala do Canvas](set-room-rosters.md) · [Consulte os guias de fiscalização independente](index.md)

[Crie uma turma diretamente no Examina](create-first-class.md).
