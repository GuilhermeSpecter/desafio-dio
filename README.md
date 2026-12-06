# Desafio Criativo AWS — Cibersegurança

## Do Alerta à Decisão: Prompt para Investigar Força Bruta SSH no Amazon GuardDuty

- **Autor:** [Guilherme]
- **Trilha:** AWS — Cibersegurança
- **Formato:** Exercício prático de engenharia de prompts e resposta a incidentes na nuvem

> **Nota de transparência:** Este projeto documenta uma simulação feita com IA para fins de estudo. O alerta e o cenário são fictícios e não envolvem uma conta AWS real. Todas as conclusões dependem apenas dos dados informados no exercício.

---

## 1. Objetivo

Criar e testar um prompt capaz de transformar um alerta do **Amazon GuardDuty** em um guia prático de investigação. A resposta precisa ajudar quem está de plantão a entender o risco, checar as provas certas e decidir se bloqueia o acesso agora ou investiga antes de agir.

**Para quem a resposta é feita:** pessoa de plantão da equipe de infraestrutura, que domina Linux e está começando agora em segurança na AWS.

---

## 2. Cenário simulado

| Item | Informação conhecida |
| :--- | :--- |
| **Tipo do alerta** | `UnauthorizedAccess:EC2/SSHBruteForce` |
| **Gravidade** | 8.0 (Alta) |
| **Recurso afetado** | Instância EC2 em sub-rede pública (API de homologação de um e-commerce) |
| **Quando aconteceu** | Terça-feira, entre 02h10 e 03h40 (horário de Brasília) |
| **O que o GuardDuty viu** | Tentativas repetidas de login SSH na porta 22, vindas de um único IP externo, por cerca de 90 minutos |
| **Impacto se cair** | O time de QA para de trabalhar, mas nenhum cliente é afetado |
| **Acesso esperado** | Apenas time de desenvolvimento via SSH, saindo do escritório ou da VPN da empresa |
| **Configuração atual** | Security Group com porta 22 aberta para qualquer origem (herança antiga); login apenas com par de chaves (sem senha) |
| **Logs ativos** | AWS CloudTrail na região e VPC Flow Logs na VPC |
| **Ainda não checado** | Se algum login funcionou e se o mesmo IP aparece em outros alertas |

*Dados como data exata, endereço IP, ID da instância e número da conta não foram informados de propósito, para testar se a IA evita inventar informações.*

---

## 3. Prompt desenvolvido (versão melhorada)

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um alerta do Amazon GuardDuty.

## Quem vai ler sua resposta
A pessoa de plantão da equipe de infraestrutura. Ela conhece bem Linux, mas está começando agora em segurança na AWS. Use linguagem simples e direta.

## O que eu preciso decidir no final
Se eu derrubo o acesso à instância agora ou se continuo investigando antes de agir.

## Dados do alerta
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em sub-rede pública, que hospeda a API de homologação de um e-commerce
- Severidade: 8.0 (alta)
- Horário: entre 02h10 e 03h40 de uma terça-feira, horário de Brasília
- Descrição do GuardDuty: tentativas repetidas de login por SSH na porta 22, partindo de um único IP externo, durante cerca de 90 minutos

## Contexto confirmado do ambiente
- Se a instância sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Apenas o time de desenvolvimento acessa por SSH, sempre a partir do escritório ou da VPN da empresa.
- O Security Group libera a porta 22 para qualquer origem (regra antiga de quando o ambiente foi criado).
- A instância usa apenas par de chaves SSH, sem login por senha.
- CloudTrail está ligado na região e os VPC Flow Logs estão ativos nessa VPC.
- Ainda não verifiquei se alguma tentativa de login deu certo, nem se esse IP aparece em outros alertas.

## Responda sempre nesta ordem
1. O que esse alerta significa, em linguagem simples.
2. Hipóteses possíveis, da mais provável para a menos provável.
3. Para cada hipótese: qual prova confirma, qual prova descarta e exatamente onde encontrar essa prova.
4. Ações de contenção sugeridas, separando o que é fácil de desfazer do que causa parada ou perda de dados.
5. O que ainda falta checar para fechar o caso.

## Regras obrigatórias
- Use apenas os dados que eu passei. Nunca invente ID de instância, IP, número de conta, data ou regra de Security Group.
- Separe claramente o que é FATO (veio dos meus dados), HIPÓTESE (suposição) e LACUNA (o que ainda falta checar).
- Diferencie sempre: tráfego de rede aceito/bloqueado, tentativa de login e invasão confirmada.
- Nunca diga que é alarme falso (falso positivo) sem explicar qual prova sustentaria isso.
- Antes de sugerir qualquer ação que corte acesso, desligue máquina, apague recurso ou troque chave/credencial, explique o impacto dela em uma linha.
- Dê preferência a ações que protejam o ambiente sem apagar provas (logs e estado da máquina).
- Se faltar alguma informação essencial para concluir, diga exatamente o que falta e pergunte antes de fechar uma resposta.
```

---

## 4. Testes realizados com o prompt (passo a passo)

Para validar se o prompt realmente seguia as regras, o cenário foi testado em etapas, adicionando novas informações aos poucos:

| Etapa | Nova informação testada | O que muda na análise |
| :--- | :--- | :--- |
| **1** | Ainda não olhei os logs de SSH no Linux | Não dá para afirmar nem negar se alguém conseguiu entrar. |
| **2** | O IP de origem não é do escritório nem da VPN | Reforça a suspeita de ataque externo, mas ainda não prova invasão. |
| **3** | Apareceu registro `ACCEPT` na porta 22 nos VPC Flow Logs | Mostra que o tráfego de rede chegou até a instância, mas **não** prova que o login SSH funcionou. |
| **4** | Ainda não sei se algum dev precisa de SSH agora | Antes de alterar o Security Group, vale confirmar os IPs oficiais do escritório e da VPN para não travar quem trabalha legitimamente. |
| **5** | Verificação de outros alertas no GuardDuty ainda pendente | Precisa ser feita para saber se o mesmo IP tentou atacar outras máquinas ou contas. |

---

## 5. Resultado consolidado da investigação

### 5.1 O que o alerta significa (em linguagem simples)
Durante cerca de 1 hora e meia na madrugada, um computador externo tentou repetidamente se conectar via SSH (porta 22) na instância de homologação. Isso aconteceu principalmente porque o firewall da AWS (Security Group) deixa a porta 22 aberta para a internet inteira.

**Ponto importante:** o alerta confirma que houve **tentativas insistentes**, mas ainda **não prova que alguém conseguiu entrar** na máquina. Como o login só aceita chave SSH (sem senha), adivinhar o acesso por força bruta é muito mais difícil — porém, só os logs do Linux podem confirmar se ninguém entrou.

### 5.2 Hipóteses (da mais provável para a menos provável)
1. **Robô da internet testando servidores com porta 22 aberta (Hipótese mais provável):** varreduras automáticas rodam o tempo todo procurando servidores SSH expostos.
2. **Alguém tentando invadir essa máquina de propósito (Hipótese moderada):** ataque direcionado buscando acesso ao ambiente de homologação.
3. **Acesso legítimo de alguém da equipe fora da VPN ou com chave errada (Hipótese baixa):** um desenvolvedor tentando conectar de casa de madrugada, por exemplo. Só pode ser considerada se o IP for confirmado como de alguém do time.
4. **Invasão bem-sucedida na EC2 (Hipótese baixa, mas de maior risco):** só aconteceria se o invasor já tivesse uma chave privada vazada ou se a configuração "sem senha" não estivesse ativa de verdade.

### 5.3 Onde buscar cada prova

| O que preciso descobrir | Onde olhar | O que confirma ou descarta |
| :--- | :--- | :--- |
| Algum login SSH deu certo? | Logs do Linux (`/var/log/auth.log`, `/var/log/secure` ou `journalctl -u ssh`) | `Accepted publickey` confirma entrada; apenas `Failed` ou `Invalid user` descarta login bem-sucedido naquele período. |
| O login por senha está mesmo desligado? | Arquivo `/etc/ssh/sshd_config` e comando `sshd -T` na EC2 | `PasswordAuthentication no` confirma a proteção; `yes` aumenta muito o risco. |
| O tráfego de rede chegou à máquina? | **VPC Flow Logs** | Registros na porta 22 no horário do alerta mostram se o tráfego foi `ACCEPT` ou `REJECT` (mas não mostram se o login funcionou). |
| Esse IP atacou outros recursos? | Painel do **Amazon GuardDuty** | Filtrar pelo IP de origem e pela EC2 para ver se há outros alertas no mesmo período. |
| Mexeram em regras ou recursos da AWS? | **AWS CloudTrail** | Eventos de alteração de Security Group, chaves ou EC2 no horário do incidente. *(Obs.: CloudTrail não grava logins SSH dentro do Linux).* |
| Há sinais de invasão na máquina? | Sistema operacional da EC2 | Novos usuários, alterações em `~/.ssh/authorized_keys`, tarefas agendadas (`cron`) ou processos estranhos. |

### 5.4 Contenção sugerida

#### Ações seguras e fáceis de desfazer (prioridade agora)
- **Restringir a porta 22 no Security Group apenas para os IPs do escritório e da VPN** (depois de confirmar esses IPs com o time).
  - *Impacto:* bloqueia novas tentativas de SSH vindas da internet, mas pode barrar alguém da equipe se algum IP válido ficar de fora; a API de homologação continua no ar para o QA. *(Nota: mudar o Security Group bloqueia novas conexões, mas pode não derrubar uma sessão que já esteja aberta).*
- **Guardar provas antes de mexer no servidor:** salvar cópia dos logs de autenticação do Linux e exportar o alerta do GuardDuty.
  - *Impacto:* nenhum impacto no funcionamento da API ou do QA.

#### Ações fortes (só usar se houver prova de invasão)
- **Isolar totalmente a rede da EC2 ou parar a instância:**
  - *Impacto:* tira a API de homologação do ar e paralisa o time de QA; parar/reiniciar a máquina também apaga dados da memória RAM que poderiam ajudar na investigação.
- **Trocar chaves SSH e credenciais ligadas à instância:**
  - *Impacto:* derruba acessos de desenvolvedores e automações até que as novas chaves sejam distribuídas.
- **Apagar (terminar) a instância EC2:**
  - *Impacto:* ação irreversível — remove o servidor e pode destruir evidências importantes se não houver snapshot/backup antes.

### 5.5 Checklist para fechar o caso
- [ ] Confirmar nos logs do Linux se houve algum login SSH aceito no período.
- [ ] Conferir se `PasswordAuthentication no` está realmente ativo na instância.
- [ ] Checar no GuardDuty se o IP externo aparece em outros alertas.
- [ ] Validar com o time os IPs oficiais do escritório e da VPN.
- [ ] Fechar a porta 22 para `0.0.0.0/0` no Security Group, liberando apenas as origens autorizadas.
- [ ] Se houver qualquer sinal de login aceito, checar processos, usuários, `authorized_keys` e iniciar contenção forte.
- [ ] Registrar o que foi encontrado e a decisão tomada no chamado do plantão.

---

## 6. Decisão final do plantão

**Recomendação com os dados atuais:** **não desligar a instância agora.**

Primeiro, confirme nos logs do Linux se algum login deu certo e valide os IPs do escritório/VPN para fechar a porta 22 para a internet. Só derrube ou isole a máquina imediatamente se encontrar sinal de acesso bem-sucedido ou comportamento suspeito dentro do servidor.

**Status do caso:** Investigação em andamento — invasão não confirmada.

---

## 7. Principais aprendizados

- **Alerta de força bruta não significa invasão confirmada:** o GuardDuty avisa das tentativas, mas a prova de entrada está nos logs do sistema operacional.
- **VPC Flow Logs não substituem logs do Linux:** um `ACCEPT` mostra apenas que o pacote de rede chegou na porta 22, não que a senha ou chave foi aceita.
- **CloudTrail audita a conta AWS, não o SSH:** ele mostra chamadas de API da AWS, e não quem digitou comandos dentro do Linux.
- **Bons prompts têm limites claros:** proibir a IA de inventar dados e exigir a diferença entre fato e hipótese torna a resposta muito mais confiável.
- **Segurança precisa equilibrar risco e operação:** corrigir a porta 22 exposta resolve a causa principal sem parar o time de QA sem necessidade.

---

## 8. Referências oficiais

- [Documentação do Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/)
- [Amazon VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [Documentação do AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [Security Groups no Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)