# Teste de autenticação SMB e FTP em laboratório virtual

O objetivo do exercício foi avaliar se a máquina virtual Metasploitable 2 aceitava senhas previsíveis nos serviços SMB e FTP. As imagens mostram tentativas de autenticação pela rede. **Nenhuma das capturas confirma acesso bem-sucedido.**

## Ambiente do laboratório

| Componente | Função |
| --- | --- |
| VirtualBox | Hospedagem das máquinas virtuais |
| Kali Linux | Sistema de origem das verificações |
| Metasploitable 2 | Máquina avaliada no endereço privado xxx.xxx.xxx.xxx |
| Medusa 2.3 | Ferramenta que registrou as verificações de autenticação |

O autor informou a plataforma de virtualização e o sistema de destino. As capturas mostram o terminal do Kali e a versão do Medusa. A configuração de rede do VirtualBox não aparece nas imagens.

As imagens SMB e FTP desta página foram editadas com ferramenta generativa para desfocar os endereços IP. A edição também alterou a resolução e a renderização do texto. Para conferência literal dos registros, os originais estão no commit inicial do repositório.

## 1. Preparação das listas

![Criação das duas listas no terminal do Kali](01-listas-de-usuarios-e-senhas.png)

O terminal mostra a criação de dois arquivos de texto. O primeiro contém três identificadores de conta. O segundo contém cinco senhas candidatas. A separação permite comparar os dados planejados com as entradas visíveis nos registros.

As duas saídas do Medusa indicam quatro senhas por conta. A quinta entrada da captura de preparação não aparece em nenhuma delas. Como essa captura não exibe horário, não é possível determinar qual versão da lista estava disponível em cada execução.

## 2. Verificações no serviço SMB

![Registros de autenticação SMB no Medusa](02-verificacoes-smb.png)

O módulo SMB aparece como **smbnt**. Todas as linhas visíveis têm o horário de 07h32min58s. Para cada uma das três contas, o contador de senhas avança de 1 a 4 antes de passar à próxima conta. A captura apresenta 12 registros de verificação.

O segundo identificador aparece com um sufixo adicional em relação à lista de preparação. Essa diferença deixa em aberto qual nome de conta o servidor recebeu. A imagem termina na quarta verificação da terceira conta, sem mostrar o retorno ao terminal ou um resultado final.

## 3. Verificações no serviço FTP

![Mensagem de erro inicial e registros posteriores do FTP](03-verificacoes-ftp.png)

A primeira execução termina com uma mensagem informando que faltou identificar o módulo. O erro ocorreu na configuração local da ferramenta. Essa mensagem não permite concluir que o servidor recusou uma senha.

Na execução seguinte, o terminal identifica o módulo FTP. Os registros vão de 07h43min59s a 07h44min34s e mostram quatro verificações para cada uma das três contas. O segundo identificador apresenta a mesma divergência observada no SMB. Após o 12º registro, o terminal volta ao prompt.

## Interpretação dos resultados

| Serviço | Verificações visíveis | Última evidência | Resultado da autenticação |
| --- | ---: | --- | --- |
| SMB | 12 | Quarta verificação da terceira conta | Inconclusivo |
| FTP | 12 | Retorno ao terminal | Inconclusivo |

As 24 linhas marcadas como **ACCOUNT CHECK** registram verificações. Os contadores indicam o progresso da execução. Para classificar cada tentativa como aceita ou recusada, seria necessário consultar os registros de autenticação da máquina de destino nos horários correspondentes, considerando eventuais diferenças entre os relógios das VMs.

## Análise defensiva

- **Auditoria** — Comparar horário, origem, serviço, conta recebida e resultado registrado pelo servidor. Conferir especialmente como o servidor interpretou o segundo identificador.
- **Monitoramento** — Verificar se houve alertas para falhas repetidas em várias contas a partir da mesma origem e se o monitoramento reuniu os eventos de SMB e FTP.
- **Proteção das contas** — Avaliar políticas de senhas únicas, limitação de tentativas e bloqueio temporário. As imagens não mostram quais controles estavam ativos.
- **Privacidade** — As capturas originais exibem nomes de conta e senhas candidatas em texto claro.
