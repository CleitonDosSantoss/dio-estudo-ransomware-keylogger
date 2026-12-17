# 🛡️ Estudo de Cibersegurança: Funcionamento e Defesa contra Ransomware e Keylogger

Repositório desenvolvido para o desafio prático da **DIO (Digital Innovation One)** com foco em compreender, de forma conceitual e defensiva, o funcionamento de ameaças como **Ransomware** e **Keylogger**, bem como as principais estratégias de prevenção, detecção e mitigação em ambientes reais.

> ⚠️ **Aviso Legal:** Todo o conteúdo e os estudos registrados neste repositório têm finalidade estritamente educacional e defensiva, realizados em ambiente controlado.

---

## 📋 Sumário

1. [Objetivos de Aprendizagem](#-objetivos-de-aprendizagem)
2. [Conceitos Estudados](#-conceitos-estudados)
   - [Ransomware (Sequestro de Dados)](#-ransomware-sequestro-de-dados)
   - [Keylogger (Captura de Digitação)](#-keylogger-captura-de-digitação)
3. [Passo a Passo e Evidências dos Testes](#-passo-a-passo-e-evidências-dos-testes)
4. [Vetores Comuns de Infecção](#-vetores-comuns-de-infecção)
5. [Estratégias de Defesa, Prevenção e Mitigação](#-estratégias-de-defesa-prevenção-e-mitigação)
6. [Estrutura do Repositório](#-estrutura-do-repositório)

---

## 🎯 Objetivos de Aprendizagem

- Compreender a lógica por trás do funcionamento de **Ransomwares** e **Keyloggers**.
- Identificar como essas ameaças exploram vulnerabilidades técnicas e fatores humanos (engenharia social).
- Analisar estratégias de detecção e resposta a incidentes.
- Documentar boas práticas de proteção para usuários e ambientes corporativos.

---

## 🔍 Conceitos Estudados

### 🔒 Ransomware (Sequestro de Dados)
O **Ransomware** é um tipo de malware que impede o acesso legítimo a arquivos ou sistemas — geralmente por meio de criptografia simétrica ou assimétrica — exigindo um pagamento (*resgate*) para liberar a chave de descriptografia.

**Ciclo típico de atuação:**
1. **Acesso Inicial:** entrada por anexos maliciosos (*phishing*), serviços expostos (como RDP sem proteção) ou vulnerabilidades não corrigidas.
2. **Descoberta e Impacto:** enumeração de diretórios locais e compartilhamentos de rede para cifrar documentos relevantes.
3. **Nota de Resgate:** criação de um arquivo de texto ou alteração de tela informando o ocorrido e instruindo sobre o suposto resgate.

---

### ⌨️ Keylogger (Captura de Digitação)
O **Keylogger** é um mecanismo de monitoramento que registra as teclas pressionadas pelo usuário, podendo capturar credenciais, mensagens e dados sensíveis.

**Pontos críticos de risco:**
- **Persistência e Execução Discreta:** execução em segundo plano sem interface visível para o usuário (como o uso da extensão `.pyw` no Windows).
- **Armazenamento Local:** gravação temporária dos registros em arquivos de texto antes da coleta.
- **Exfiltração:** tentativa de envio das informações coletadas para fora da máquina (ex.: via protocolos de rede ou e-mail).

---

## 🧪 Passo a Passo e Evidências dos Testes

Todos os testes abaixo foram executados em ambiente local controlado, com entradas fictícias criadas exclusivamente para validar o comportamento e compreender como detectá-lo.

### Etapa 1: Captura Local de Teclas em Arquivo `.txt`
Inicialmente, foi testado o registro local das teclas digitadas no arquivo `log.txt`. Durante os testes, também foi observado o comportamento de teclas especiais (como setas de navegação e `Page Down`), que exigem tratamento específico para não gerar erro de tipo (`TypeError`) ao gravar no arquivo.

![Captura local de teclas em log.txt](./images/capturando.png)

### Etapa 2: Execução do Teste com Envio Automatizado
Na segunda etapa, o script `keylogger_email.py` foi executado no terminal enquanto um texto fictício de teste (`"Keylogger teste envio por email"`) era digitado no editor, simulando o cenário em que dados digitados em outra janela são coletados em segundo plano.

![Execução do teste de envio por e-mail](./images/keyloogerlogEmail.png)

### Etapa 3: Validação do Recebimento (Simulação de Exfiltração)
Por fim, verificou-se o recebimento da mensagem de teste na caixa de entrada configurada para o laboratório, evidenciando por que regras de **firewall de saída (egress filtering)** e monitoramento de conexões SMTP são essenciais para impedir vazamento de dados.

![E-mail recebido com os dados de teste capturados](./images/emailKeylogger.png)

---

## 🚨 Vetores Comuns de Infecção

- **Engenharia Social e Phishing:** e-mails com anexos falsos, links maliciosos ou falsas atualizações de software.
- **Execução de Scripts Não Confiáveis:** abertura de arquivos com extensões executáveis ou de script sem verificação de origem.
- **Falta de Atualizações (Patch Management):** sistemas operacionais e aplicações desatualizados.
- **Privilégios Excessivos:** usuários operando cotidianamente com contas administrativas.

---

## 🛡️ Estratégias de Defesa, Prevenção e Mitigação

A proteção eficaz contra esse tipo de ameaça depende de **defesa em profundidade** (múltiplas camadas):

| Camada de Defesa | Medida Prática | Como Ajuda |
| :--- | :--- | :--- |
| **Antivírus e EDR** | Uso de soluções com análise comportamental e heurística | Detecta padrões suspeitos, como criptografia em massa de arquivos ou monitoramento de teclado (`hooks`), bloqueando a execução em tempo real. |
| **Firewall e Monitoramento de Rede** | Regras de saída (*egress filtering*) e inspeção de tráfego | Impede conexões não autorizadas para envio de dados capturados (exfiltração via SMTP/HTTP) ou comunicação com servidores externos. |
| **Sandboxing** | Execução de arquivos suspeitos em ambiente isolado (VM/Sandbox) | Permite analisar o comportamento de arquivos desconhecidos sem comprometer o sistema principal. |
| **Backups (Regra 3-2-1)** | 3 cópias, em 2 mídias diferentes, sendo 1 *offline*/imutável | Garante a recuperação dos dados sem ceder a extorsões em caso de incidente por Ransomware. |
| **Menor Privilégio e AppLocker** | Restringir execução de scripts e evitar uso contínuo como Administrador | Limita o alcance de qualquer código malicioso caso seja executado acidentalmente. |
| **Conscientização do Usuário** | Treinamentos periódicos contra *phishing* e boas práticas digitais | Reduz drasticamente a principal porta de entrada de malwares: o fator humano. |

---

## 📁 Estrutura do Repositório

```text
.
├── README.md               # Documentação do estudo, análise e medidas de defesa
├── images/                 # Capturas de tela e evidências do ambiente de testes
├── keylogger.pyw           # Arquivo do exercício prático local
├── keylogger_email.py      # Arquivo do exercício prático local
└── log.txt                 # Registro local dos testes realizados
```
