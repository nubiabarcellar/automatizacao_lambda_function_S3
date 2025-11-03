# Automação com AWS Lambda e Amazon S3

## AWS Lambda

Serviço de computação serverless da AWS.

Permite executar código sem necessidade de gerenciar servidores.

É acionado por eventos, como o upload de um arquivo no S3 ou uma solicitação via API Gateway.

Cobra apenas pelo tempo de execução, tornando o uso eficiente em custos.

## Amazon S3 (Simple Storage Service)

Serviço de armazenamento de objetos escalável e seguro.

Ideal para armazenar arquivos, logs, backups e dados de aplicações.

Permite integração direta com o Lambda, possibilitando automação de fluxos (por exemplo, processar um arquivo assim que for enviado).

## Integração Lambda + S3

Quando um arquivo é enviado (evento PUT) para um bucket S3, o Lambda pode ser automaticamente acionado.

Essa automação é usada para tarefas como:

Processamento de imagens ou vídeos.

Conversão de formatos de arquivo.

Envio de notificações.

Extração e tratamento de dados.

## Conclusão

Este desafio reforça a importância da automação de tarefas em nuvem, utilizando os recursos serverless da AWS.
A prática contribui para o desenvolvimento de habilidades essenciais em infraestrutura como código, computação em nuvem e documentação técnica profissional.
