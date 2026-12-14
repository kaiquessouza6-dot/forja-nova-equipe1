Cinco comandos de administração

Comando de administração #1
“uname -a && lsb_release -a”


Objetivo:
Verificar a versão do kernel Linux, arquitetura do processador e a distribuição/versão exata do sistema operacional. 


O que evidencia:
 Comprova que a instância está rodando o **Ubuntu 24.04 LTS** em arquitetura 64 bits (`x86_64` ou `aarch64`), atendendo aos requisitos de software definidos. ## 2. `lscpu && free -h` 


Comando de administração #2
“lscpu && free -h”


Objetivo:
Inspecionar os recursos de processamento (núcleos, threads, modelo da CPU) e a alocação de memória RAM e Swap em formato legível (`-h`) 


O que evidencia:
 Valida o dimensionamento de hardware provisionado para a VM/instância (quantidade de vCPUs e memória total/disponível). 


Comando de administração #3
“df -h” 
Objetivo:
Exibir o espaço total, utilizado e disponível nas partições e sistemas de arquivos montados. 


O que evidencia: 
Comprova a capacidade de armazenamento alocada no disco raiz (`/`) e garante que há espaço livre suficiente para operação e instalação de pacotes. 


Comando de administração #4
“ss -tulp “

Objetivo:
Listar todas as portas TCP e UDP em estado de escuta (`LISTEN`) e os respectivos processos/serviços associados. 


O que evidencia:
Comprova que o serviço SSH (`sshd`) está ativo e escutando na **porta 22** (além de permitir auditar se não há serviços indevidos expostos). 
 
Comando de administração #5
“sudo sshd -T | grep -E “


Objetivo:
Consultar a configuração efetiva em tempo de execução do daemon SSH (`sshd`) filtrando os métodos de autenticação. 


O que evidencia: 
 Comprova que o login por senha está explicitamente desativado (`passwordauthentication no`) e que apenas a autenticação via chave criptográfica está habilitada (`pubkeyauthentication yes`). 
