# Evidências dos Slides 1 a 7

Esta pasta reúne anotações, resumos e materiais
de apoio referentes aos Slides 1 a 7.

## Materiais
- Anotações dos slides
- Resumos
- Imagens e capturas de tela

Síntese – Integrador de Soluções em Nuvem
O material Integrador de Soluções em Nuvem apresenta conceitos e atividades práticas relacionados à criação, configuração, segurança e automação de infraestruturas em nuvem.
O curso utiliza como exemplo a empresa fictícia Metalúrgica Forja Nova, cujo objetivo é modernizar sua infraestrutura tecnológica, hospedando seu portal na nuvem, conectando os equipamentos industriais e automatizando processos.
1. Fundamentos da computação em nuvem
A computação em nuvem permite utilizar servidores, armazenamento e softwares pela internet, sem precisar manter toda a infraestrutura fisicamente na empresa.
Existem três principais modelos:
IaaS: infraestrutura como serviço.
PaaS: plataforma como serviço.
SaaS: software como serviço.
A hospedagem de conteúdo permite manter sites e sistemas disponíveis por meio de servidores conectados à internet.
2. Máquinas virtuais e sistemas operacionais
Uma máquina virtual funciona como um computador dentro de outro computador, utilizando recursos como processador, memória RAM e armazenamento.
O material apresenta a utilização do VirtualBox para criar uma máquina virtual com Ubuntu Server 24.04 LTS.
Também aborda:
Configuração de CPU e memória.
Instalação de sistemas operacionais.
Administração de usuários.
Gerenciamento de permissões.
Utilização de comandos Linux.
3. Segurança e autenticação
A segurança é fundamental para proteger servidores e informações.
O conteúdo apresenta a autenticação por chaves SSH, utilizando uma chave pública no servidor e uma chave privada mantida pelo usuário.
Também aborda:
Configuração de firewall.
Controle de portas de acesso.
Princípio do menor privilégio.
Atualização de sistemas.
Proteção de bancos de dados.
O objetivo é permitir somente os acessos necessários e reduzir os riscos de invasões.
4. Redes e bancos de dados
O material explica como os dispositivos se comunicam dentro de uma infraestrutura em nuvem.
São apresentados conceitos como:
IP público e IP privado.
Sub-redes.
Gateways.
Portas de comunicação.
Conexões seguras.
Também são trabalhados bancos de dados com MySQL, criação de tabelas e gerenciamento de usuários com permissões restritas.
5. Backup e recuperação de dados
O backup é utilizado para proteger informações contra perdas e falhas.
O material apresenta a regra 3-2-1:
Manter 3 cópias dos dados.
Utilizar 2 mídias diferentes.
Manter 1 cópia fora do local principal.
Outro ponto importante é testar a restauração dos arquivos, garantindo que os dados possam ser recuperados quando necessário.
6. Integração de serviços e IoT
A integração de serviços permite que diferentes sistemas troquem informações automaticamente.
No projeto Forja Nova, sensores monitoram a temperatura dos fornos e enviam informações para a nuvem.
O conteúdo apresenta o protocolo MQTT, utilizado na comunicação entre dispositivos IoT.
São trabalhados:
Sensores de temperatura.
Broker MQTT.
Publicadores e assinantes.
Banco de dados.
Controle de acesso.
Monitoramento em tempo real.
7. Automação e CI/CD
CI/CD é um conjunto de práticas que automatiza o desenvolvimento, os testes e a publicação de aplicações.
O material apresenta ferramentas como:
Docker: criação e execução de containers.
Jenkins: automação de processos e pipelines.
Terraform: criação e gerenciamento de infraestrutura por código.
A automação reduz erros manuais, facilita atualizações e permite retornar a versões estáveis quando necessário.
