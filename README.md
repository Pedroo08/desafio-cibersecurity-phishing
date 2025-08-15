# Estudo de Caso: Ataque de Phishing com SEToolkit

**AVISO:** Este documento foi criado exclusivamente para fins educacionais e de conscientização em segurança da informação. A realização de ataques de phishing contra pessoas ou sistemas sem consentimento prévio e explícito é ilegal, antiética e pode resultar em severas consequências legais. O conhecimento aqui apresentado deve ser utilizado para defesa e prevenção, nunca para atividades maliciosas.

---

## O que é Phishing?

O **Phishing** é um tipo de ataque de engenharia social usado para enganar indivíduos e fazê-los revelar informações sensíveis, como nomes de usuário, senhas, números de cartão de crédito ou informações bancárias.

O atacante cria uma isca, geralmente um e-mail ou uma página da web que se passa por uma entidade confiável (como um banco, uma rede social ou um serviço de e-mail). A vítima, acreditando estar em um ambiente seguro, insere suas credenciais, que são então capturadas pelo atacante.

---

## Demonstração do Vetor de Ataque

O exemplo a seguir demonstra como um atacante poderia usar o Social-Engineer Toolkit (SEToolkit) no Kali Linux para criar uma página de login falsa do Facebook e capturar as credenciais inseridas.

### Ferramentas Utilizadas

* **Kali Linux:** Uma distribuição Linux focada em testes de penetração e auditoria de segurança.
* **Social-Engineer Toolkit (SEToolkit):** Um framework de código aberto projetado para testes de penetração com foco em engenharia social.

### Processo de Configuração do Ataque

O atacante seguiria estes passos em seu ambiente controlado:

1.  **Elevar Privilégios:**
    Obter acesso root para executar as ferramentas de rede necessárias.
    ```bash
    sudo su
    ```

2.  **Iniciar o SEToolkit:**
    Executar a ferramenta a partir do terminal.
    ```bash
    setoolkit
    ```

3.  **Selecionar o Tipo de Ataque:**
    O menu do SEToolkit oferece várias opções. Para este cenário, o caminho é:
    * `1) Social-Engineering Attacks` (Ataques de Engenharia Social)

4.  **Selecionar o Vetor de Ataque:**
    Como o objetivo é criar uma página falsa, a escolha é:
    * `2) Web Site Attack Vectors` (Vetores de Ataque via Site)

5.  **Selecionar o Método de Ataque:**
    O objetivo é colher credenciais, então a opção é:
    * `3) Credential Harvester Attack Method` (Método de Ataque de Coleta de Credenciais)

6.  **Selecionar a Técnica de Criação:**
    Para replicar um site existente de forma rápida:
    * `2) Site Cloner` (Clonador de Site)

7.  **Configurar o Servidor Local:**
    O atacante precisa do endereço IP de sua própria máquina (na rede local) para onde as vítimas serão direcionadas. O comando a seguir exibe as configurações de rede:
    ```bash
    ifconfig
    ```
    O endereço (ex: `192.168.1.10`) será usado para hospedar a página falsa.

8.  **Definir o Alvo do Clone:**
    A URL do site legítimo que será clonado.
    * `http://www.facebook.com`

Neste ponto, o SEToolkit clona a página de login do Facebook e inicia um servidor web na máquina do atacante. Qualquer dado inserido no formulário de login desta página falsa será enviado para o terminal do atacante em vez de para os servidores do Facebook.

### Resultados do Ataque

Quando uma vítima acessa o IP do atacante (através de um link malicioso) e insere seu nome de usuário e senha, as informações aparecem em texto plano no terminal do atacante, como mostrado na imagem.

![Credenciais Capturadas](./passwd.png "Exemplo de credenciais sendo capturadas pelo SEToolkit")

Isso demonstra a eficácia do ataque: as credenciais são roubadas instantaneamente, dando ao atacante acesso total à conta da vítima.

---

## Como se Proteger de Ataques de Phishing

A conscientização é a melhor defesa. Aqui estão as principais medidas de proteção:

* **Verifique a URL:** Sempre verifique o endereço no navegador. Sites falsos podem usar URLs muito parecidas com as originais (ex: `facebo0k.com` em vez de `facebook.com`).
* **Procure por HTTPS:** Sites legítimos que lidam com informações sensíveis usam `https://` (não `http://`) e exibem um ícone de cadeado na barra de endereço.
* **Desconfie de Links:** Não clique em links suspeitos recebidos por e-mail, SMS ou mensagens. Se precisar acessar um serviço, digite o endereço diretamente no navegador.
* **Ative a Autenticação de Dois Fatores (2FA):** Esta é a medida de segurança mais importante. Mesmo que um atacante roube sua senha, ele não conseguirá acessar sua conta sem o segundo fator de autenticação (um código do seu celular, por exemplo).
* **Use um Gerenciador de Senhas:** Eles podem ajudar a identificar sites falsos, pois só preencherão automaticamente as credenciais na URL correta e legítima.
