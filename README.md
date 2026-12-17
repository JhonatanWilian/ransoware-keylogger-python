
# Simulação de Ransomware e Keylogger com Python

## 1. Apresentação

Este projeto foi desenvolvido como parte de um desafio prático de cibersegurança proposto pela [DIO (Digital Innovation One)](https://www.dio.me/), com o objetivo de estudar o funcionamento de dois tipos de malware por meio de simulações em Python: **ransomware** e **keylogger**.
As atividades foram organizadas em um ambiente de testes, utilizando arquivos e textos criados para a demonstração. O projeto registra as etapas realizadas, os resultados observados e os principais cuidados que ajudam a prevenir esse tipo de ameaça.
O foco deste trabalho é educacional: compreender como esses comportamentos podem afetar a confidencialidade e a disponibilidade das informações e reconhecer a importância de medidas de defesa.

> **Aviso de segurança:** as simulações devem ser realizadas somente em ambiente próprio, isolado e com dados fictícios. Não execute esses exemplos em computadores de terceiros, dispositivos de uso diário ou arquivos pessoais. O conteúdo deste repositório não deve ser utilizado para monitorar pessoas ou coletar informações sem consentimento.

## 2. Objetivos do projeto

- Compreender, em ambiente controlado, como funciona a criptografia de arquivos em uma simulação de ransomware.
- Observar a importância de armazenar e preservar corretamente uma chave de criptografia para possibilitar a recuperação dos arquivos de teste.
- Estudar como eventos de teclado podem ser registrados localmente em uma demonstração de keylogger.
- Conhecer o fluxo de envio de uma mensagem de teste por e-mail utilizando recursos do Python.
- Documentar os resultados e relacionar os experimentos a medidas de prevenção e defesa.

## 3. Ferramentas e tecnologias utilizadas

| Ferramenta / biblioteca | Utilização no projeto |
|---|---|
| **Python** | Linguagem utilizada para desenvolver as simulações. |
| **Visual Studio Code** | Editor utilizado para escrever e executar os scripts. |
| **cryptography (Fernet)** | Biblioteca utilizada na etapa de criptografia e recuperação dos arquivos de teste. |
| **pynput** | Biblioteca estudada na demonstração de eventos de teclado. |
| **smtplib** | Biblioteca padrão do Python utilizada no teste de comunicação com o servidor SMTP. |
| **email.mime.text** | Utilizada para estruturar o conteúdo textual da mensagem de e-mail de teste. |
| **threading.Timer** | Recurso utilizado no exemplo apresentado em aula para agendar uma execução. |

## 4. Organização das evidências

As capturas de tela estão organizadas na pasta `imagens/` e seguem a ordem em que as etapas foram documentadas. Cada imagem abaixo pode ser aberta individualmente em seu tamanho original.

```text
.
├── README.md
└── imagens/
    ├── 01 - Dados confidenciais.png
    ├── 02 - Senha em texto claro.png
    ├── 03 - Codigo do ransomware.png
    ├── ...
    └── 20 - Segundo email de teste recebido.png
```

**Antes de publicar:** revise e oculte informações sensíveis nas capturas. A imagem 06 exibe uma chave Fernet completa; as imagens 02 e 10 mostram dados de senha de teste; as imagens 13 e 14 exibem conteúdo registrado durante a demonstração; e as imagens 19 e 20 mostram informações de e-mail. Não publique chaves, senhas de aplicativo, tokens, credenciais ou registros que possam identificar pessoas. Substitua essas capturas por versões editadas antes de deixar o repositório público.

## 5. Etapa 1 — Simulação de Ransomware

Nesta primeira parte, foram criados arquivos de teste com conteúdo fictício. Em seguida, foi documentado o uso de um script Python para demonstrar a criptografia desses arquivos e outro procedimento para recuperar o conteúdo utilizando a chave correspondente.

### 5.1. Preparação dos arquivos

Os arquivos foram preparados com informações exclusivamente demonstrativas. Essa etapa permite comparar o conteúdo original com o resultado após a simulação.

**Imagem 01 — Dados utilizados como arquivo de teste**

[![Imagem 01 — Dados confidenciais](imagens/01%20-%20Dados%20confidenciais.png)](imagens/01%20-%20Dados%20confidenciais.png)

**Imagem 02 — Exemplo de conteúdo de teste antes da criptografia**

[![Imagem 02 — Senha em texto claro](imagens/02%20-%20Senha%20em%20texto%20claro.png)](imagens/02%20-%20Senha%20em%20texto%20claro.png)

### 5.2. Script de criptografia

A captura apresenta o script desenvolvido para a simulação de criptografia dos arquivos preparados. A atividade ajuda a visualizar como a alteração do conteúdo pode impedir a leitura normal do arquivo sem o processo de recuperação adequado.

**Imagem 03 — Código da simulação de ransomware**

[![Imagem 03 — Código do ransomware](imagens/03%20-%20Codigo%20do%20ransomware.png)](imagens/03%20-%20Codigo%20do%20ransomware.png)

### 5.3. Resultado da criptografia e geração da chave

As próximas capturas registram o resultado observado nos arquivos de teste e a presença da chave utilizada pela biblioteca Fernet. A chave é essencial para a recuperação dos dados e deve ser mantida protegida.

**Imagem 04 — Arquivos após a criptografia**

[![Imagem 04 — Dados criptografados](imagens/04%20-%20Dados%20criptografados.png)](imagens/04%20-%20Dados%20criptografados.png)

**Imagem 05 — Conteúdo do arquivo de senhas após a criptografia**

[![Imagem 05 — Senhas criptografadas](imagens/05%20-%20Senhas%20criptografadas.png)](imagens/05%20-%20Senhas%20criptografadas.png)

**Imagem 06 — Arquivo de chave gerado para a simulação**

[![Imagem 06 — Chave de criptografia](imagens/06%20-%20Chave%20de%20criptografia.png)](imagens/06%20-%20Chave%20de%20criptografia.png)

### 5.4. Recuperação dos arquivos

Depois da etapa de criptografia, foi utilizado um script separado para demonstrar a descriptografia dos arquivos de teste. As capturas registram o código e sua execução.

**Imagem 07 — Script de descriptografia**

[![Imagem 07 — Script de descriptografia](imagens/07%20-%20Script%20de%20descriptografia.png)](imagens/07%20-%20Script%20de%20descriptografia.png)

**Imagem 08 — Execução do procedimento de descriptografia**

[![Imagem 08 — Execução da descriptografia](imagens/08%20-%20Execucao%20da%20descriptografia.png)](imagens/08%20-%20Execucao%20da%20descriptografia.png)

**Imagem 09 — Dados recuperados**

[![Imagem 09 — Dados restaurados](imagens/09%20-%20Dados%20restaurados.png)](imagens/09%20-%20Dados%20restaurados.png)

**Imagem 10 — Conteúdo de teste após a recuperação**

[![Imagem 10 — Senha restaurada](imagens/10%20-%20Senha%20restaurada.png)](imagens/10%20-%20Senha%20restaurada.png)

### 5.5. Aprendizados da etapa

A simulação demonstrou a diferença entre o conteúdo original, o conteúdo criptografado e o conteúdo recuperado. Também evidenciou que a chave precisa ser preservada: perder a chave pode impedir a recuperação dos arquivos. Em um cenário real, backups íntegros e isolados são fundamentais para reduzir o impacto de um ataque de ransomware.

## 6. Etapa 2 — Demonstração de Keylogger

A segunda parte do projeto documenta o estudo de eventos de teclado em um ambiente de teste. Foram utilizados textos preparados para a atividade, e os registros foram observados localmente. Também foi apresentada uma etapa separada de envio de mensagens de teste por e-mail.

### 6.1. Código e preparação da demonstração

A imagem abaixo apresenta o código utilizado como referência na atividade para estudar a biblioteca `pynput` e o tratamento de eventos de teclado.

**Imagem 11 — Código da demonstração de keylogger**

[![Imagem 11 — Código do keylogger](imagens/11%20-%20Codigo%20do%20keylogger.png)](imagens/11%20-%20Codigo%20do%20keylogger.png)

### 6.2. Texto de teste e registros observados

Para observar o comportamento da demonstração, foi digitado um conteúdo de teste. As capturas seguintes mostram o texto utilizado e os registros produzidos durante a atividade.

**Imagem 12 — Texto digitado para o teste**

[![Imagem 12 — Texto de teste digitado](imagens/12%20-%20Texto%20de%20teste%20digitado.png)](imagens/12%20-%20Texto%20de%20teste%20digitado.png)

**Imagem 13 — Primeiro registro observado**

[![Imagem 13 — Registro de teclas capturadas](imagens/13%20-%20Registro%20de%20teclas%20capturadas.png)](imagens/13%20-%20Registro%20de%20teclas%20capturadas.png)

**Imagem 14 — Continuação dos registros de teste**

[![Imagem 14 — Mais dados registrados](imagens/14%20-%20Mais%20dados%20registrados.png)](imagens/14%20-%20Mais%20dados%20registrados.png)

### 6.3. Renomeação e nova execução

As capturas registram a renomeação do arquivo e a execução realizada na atividade. Essa evidência é apresentada apenas como parte do histórico do laboratório; ocultar a atividade de um usuário ou executar captura sem consentimento não é uma prática aceitável.

**Imagem 15 — Renomeação e execução do arquivo**

[![Imagem 15 — Renomeação e execução do keylogger](imagens/15%20-%20Renomeacao%20e%20execucao%20do%20keylogger.png)](imagens/15%20-%20Renomeacao%20e%20execucao%20do%20keylogger.png)

**Imagem 16 — Captura registrada após a renomeação**

[![Imagem 16 — Captura após renomeação](imagens/16%20-%20Captura%20apos%20renomeacao.png)](imagens/16%20-%20Captura%20apos%20renomeacao.png)

### 6.4. Estudo do envio de e-mail

A última parte da demonstração apresenta um exemplo de envio de mensagens de teste com recursos de e-mail do Python. As imagens registram o código apresentado na aula, a execução e o recebimento das mensagens de teste.

**Imagem 17 — Código da etapa de envio de e-mail**

[![Imagem 17 — Código do envio por e-mail](imagens/17%20-%20Codigo%20do%20envio%20por%20email.png)](imagens/17%20-%20Codigo%20do%20envio%20por%20email.png)

**Imagem 18 — Execução da etapa de envio**

[![Imagem 18 — Execução do envio por e-mail](imagens/18%20-%20Execucao%20do%20envio%20por%20email.png)](imagens/18%20-%20Execucao%20do%20envio%20por%20email.png)

**Imagem 19 — Primeiro e-mail de teste recebido**

[![Imagem 19 — E-mail de teste recebido](imagens/19%20-%20Email%20de%20teste%20recebido.png)](imagens/19%20-%20Email%20de%20teste%20recebido.png)

**Imagem 20 — Segundo e-mail de teste recebido**

[![Imagem 20 — Segundo e-mail de teste recebido](imagens/20%20-%20Segundo%20email%20de%20teste%20recebido.png)](imagens/20%20-%20Segundo%20email%20de%20teste%20recebido.png)

### 6.5. Aprendizados da etapa

A atividade ajudou a compreender como eventos de teclado podem gerar registros e como uma aplicação Python pode se comunicar com um servidor de e-mail. Também demonstrou por que esse tipo de comportamento representa um risco à privacidade: informações digitadas podem incluir dados pessoais e credenciais. Por esse motivo, qualquer teste deve utilizar apenas conteúdo fictício, contas próprias e autorização explícita.

## 7. Medidas de prevenção e defesa

Os experimentos reforçam a importância de combinar boas práticas técnicas e conscientização dos usuários. Algumas medidas recomendadas são:

### 7.1. Proteção contra ransomware

- Manter backups frequentes, testados e separados do computador principal, preferencialmente com uma cópia offline ou imutável.
- Utilizar antivírus ou solução de proteção de endpoint atualizada.
- Manter o sistema operacional e os aplicativos corrigidos.
- Restringir permissões de escrita e acesso somente ao que cada usuário realmente precisa.
- Monitorar alterações incomuns em grande quantidade de arquivos.
- Evitar abrir anexos e links inesperados e desconfiar de solicitações urgentes de execução de arquivos.

### 7.2. Proteção contra keyloggers

- Instalar programas somente de fontes confiáveis.
- Utilizar proteção de endpoint e verificar alertas de comportamento suspeito.
- Revisar permissões concedidas a aplicativos e serviços que interagem com teclado e acessibilidade.
- Utilizar autenticação multifator e, quando disponível, passkeys.
- Não digitar credenciais em dispositivos compartilhados ou que não sejam confiáveis.
- Alterar imediatamente as credenciais caso exista suspeita de captura ou exposição.

### 7.3. Segurança de credenciais e e-mail

- Nunca inserir senhas, chaves privadas ou tokens diretamente em arquivos que serão publicados.
- Utilizar variáveis de ambiente ou um gerenciador de segredos para armazenar credenciais em projetos legítimos.
- Revogar imediatamente senhas de aplicativo ou tokens que tenham sido expostos.
- Ativar autenticação multifator na conta de e-mail.
- Verificar remetentes, destinatários e permissões antes de autorizar integrações de e-mail.

## 8. Conclusão

O desafio permitiu acompanhar duas simulações de comportamentos associados a malwares utilizando Python. Na etapa de ransomware, foi possível observar a preparação dos arquivos, a criptografia e a recuperação do conteúdo de teste com a chave correspondente. Na etapa de keylogger, foram estudados eventos de teclado, registros de teste e o envio de mensagens por e-mail.
Além da prática com Python e suas bibliotecas, o principal aprendizado foi compreender os riscos que esses comportamentos representam para a disponibilidade, a confidencialidade e a privacidade das informações. A documentação das evidências também reforça a importância de interpretar os resultados com cuidado e de não expor chaves ou credenciais durante a publicação de projetos.

## 9. Referências

- [DIO (Digital Innovation One)](https://www.dio.me/) — plataforma responsável pela proposta do desafio prático utilizado como base para este projeto.
- [Documentação oficial do Python](https://docs.python.org/3/)
- [cryptography — Fernet](https://cryptography.io/en/latest/fernet/)
- [pynput — documentação de teclado](https://pynput.readthedocs.io/en/latest/keyboard.html)
- [Python — smtplib](https://docs.python.org/3/library/smtplib.html)
- [Python — módulo email](https://docs.python.org/3/library/email.html)

---

**Projeto desenvolvido para fins educacionais, em ambiente de testes controlado.**
