# PROPOSTA DE CONSULTORIA EM SEGURANÇA CIBERNÉTICA

## Cliente: LojaZeta
## Data: 17/09/2025

---

## 1. Sumário Executivo

A LojaZeta, um e-commerce em crescimento, enfrenta desafios de segurança cibernética evidenciados por incidentes recentes de SQLi, XSS e brute-force. A ausência de um SIEM centralizado e a dispersão de logs dificultam a visibilidade e a resposta a ameaças. Com uma equipe enxuta e orçamento limitado, a presente proposta visa fortalecer a postura de segurança através de uma arquitetura de defesa em camadas, monitoramento centralizado e um plano de resposta a incidentes eficaz.

**Riscos-chave:** Exposição pública da infraestrutura web/app, falta de visibilidade centralizada de logs, ausência de testes de restauração de backups, e procedimentos de resposta a incidentes reativos.

**Visão de Solução:** Implementação de um Web Application Firewall (WAF) para proteção de perímetro, segmentação de rede, hardening de sistemas, e um SIEM mínimo viável para coleta e correlação de logs. Serão estabelecidos procedimentos claros de Resposta a Incidentes baseados no framework NIST IR, com foco em quick wins e um roadmap de 30/90/180 dias.

**Ganhos Esperados:** Redução significativa da superfície de ataque, melhoria na detecção e resposta a incidentes, conformidade com as melhores práticas de segurança, aumento da resiliência operacional e proteção da reputação da marca. A solução proposta é escalável e adaptada às limitações de recursos da LojaZeta, garantindo um retorno sobre o investimento em segurança.

---

## 2. Escopo e Metodologia

### Escopo
Esta proposta abrange a consultoria em segurança cibernética para a LojaZeta, focando na arquitetura de defesa, monitoramento e SIEM, e resposta a incidentes. O escopo inclui a análise da infraestrutura atual (Nginx + Node.js + PostgreSQL em IaaS), identificação de riscos, proposição de soluções em camadas, e desenvolvimento de planos de ação para melhoria da postura de segurança.

### Metodologia
A análise foi conduzida com base nas informações fornecidas no briefing, considerando as seguintes premissas:
- A LojaZeta opera um e-commerce em crescimento com a stack Nginx, Node.js e PostgreSQL em infraestrutura de nuvem (IaaS).
- Incidentes recentes incluem tentativas de SQLi, XSS e brute-force na página de login.
- Não há SIEM implementado e os logs estão dispersos.
- Backups são realizados, mas sem testes de restauração.
- A equipe é pequena (2 devs, 1 ops) e o orçamento é limitado.
- As recomendações priorizarão quick wins (80/20) e soluções de mínimo viável para monitoramento.

---

## 3. Arquitetura de Defesa (Camadas)

A arquitetura de defesa proposta para a LojaZeta adota um modelo em camadas, visando proteger os ativos mais críticos e mitigar os riscos identificados. As camadas são:

### 3.1. Camada de Perímetro
- **Web Application Firewall (WAF/CRS):** Implementação de um WAF para proteger as aplicações web contra ataques comuns como SQLi e XSS, que foram incidentes recentes. O WAF atuará como primeira linha de defesa, filtrando tráfego malicioso antes que ele atinja o Load Balancer e as aplicações.

### 3.2. Camada de Rede
- **Segmentação de Rede:** Isolar a rede da aplicação (Node.js) e do banco de dados (PostgreSQL) da rede pública. Utilizar Virtual Private Clouds (VPCs) e sub-redes privadas para garantir que apenas o tráfego essencial e autorizado possa fluir entre os componentes.
- **Load Balancer:** Utilizar um Load Balancer para distribuir o tráfego de forma eficiente e adicionar uma camada de abstração e segurança entre o WAF e os servidores de aplicação.

### 3.3. Camada de Host
- **Hardening de Servidores:** Aplicar configurações de segurança robustas nos servidores Nginx, Node.js e PostgreSQL. Isso inclui desabilitar serviços desnecessários, configurar firewalls de host (ex: `ufw` no Linux), e garantir que as permissões de arquivos e diretórios estejam corretas.
- **IDS/IPS (Intrusion Detection/Prevention System):** Avaliar a implementação de um IDS/IPS baseado em host ou rede para detectar e, se possível, prevenir atividades suspeitas nos servidores.

### 3.4. Camada de Aplicação
- **Segurança do Código:** Implementar práticas de desenvolvimento seguro (Secure SDLC) para a aplicação Node.js, incluindo validação de entrada, sanitização de dados e uso de bibliotecas seguras. Revisões de código focadas em segurança.
- **Gerenciamento de Dependências:** Manter as dependências do Node.js atualizadas e monitorar vulnerabilidades conhecidas.

### 3.5. Camada de Dados
- **Criptografia:** Criptografar dados sensíveis em repouso (no banco de dados) e em trânsito (SSL/TLS para todas as comunicações).
- **Controle de Acesso ao Banco de Dados:** Implementar o princípio do menor privilégio para as contas de acesso ao PostgreSQL, garantindo que a aplicação tenha apenas as permissões necessárias.
- **Backups:** Garantir que os backups sejam realizados regularmente e, crucialmente, que testes de restauração sejam executados periodicamente para validar a integridade e a recuperabilidade dos dados.

### 3.6. Camada de Identidade e Acesso (IAM)
- **Autenticação Forte:** Implementar autenticação multifator (MFA) para acesso administrativo à infraestrutura e, se possível, para usuários com privilégios elevados na aplicação.
- **Gerenciamento de Acesso:** Utilizar um sistema de gerenciamento de identidade e acesso (IAM) para controlar quem tem acesso a quais recursos, com base em funções e responsabilidades.

---

## 4. Monitoramento & SIEM

A implementação de um sistema de Monitoramento e SIEM (Security Information and Event Management) é crucial para a visibilidade e detecção proativa de ameaças, especialmente considerando que a LojaZeta não possui um SIEM e tem logs dispersos.

### 4.1. Fontes de Log
Para um SIEM mínimo viável, as seguintes fontes de log devem ser centralizadas:
- **Nginx:** Logs de acesso (access.log) e erro (error.log) para monitorar tráfego web, tentativas de acesso não autorizado, erros de aplicação e ataques (ex: varredura de portas, tentativas de injeção).
- **Aplicação Node.js:** Logs da aplicação para registrar eventos de autenticação (sucesso/falha de login), transações críticas, erros internos, e atividades suspeitas de usuários.
- **PostgreSQL:** Logs do banco de dados para monitorar acessos, modificações de esquema, erros de consulta, e tentativas de acesso não autorizado ao banco de dados.
- **Sistema Operacional (Linux):** Logs de sistema (ex: `auth.log`, `syslog`) para monitorar acessos SSH, atividades de usuários privilegiados, e eventos de segurança do sistema.
- **WAF:** Logs do WAF para registrar ataques bloqueados, tentativas de exploração e padrões de tráfego malicioso.

### 4.2. Coleta e Centralização de Logs
Utilizar uma solução de coleta de logs leve (ex: Filebeat, rsyslog) para encaminhar os logs das diversas fontes para um repositório centralizado. Para um orçamento limitado, pode-se considerar soluções open-source como ELK Stack (Elasticsearch, Logstash, Kibana) ou Graylog, ou serviços gerenciados de baixo custo em nuvem.

### 4.3. Correlações e Alertas (Use Cases)
Com os logs centralizados, é possível criar regras de correlação para detectar padrões de ataque e gerar alertas acionáveis:
- **Tentativas de Login Falhas:** Múltiplas tentativas de login falhas em um curto período (ex: 5 falhas em 5 minutos) no `/login` (Nginx/App logs) -> Alerta de Brute-Force.
- **Ataques SQLi/XSS:** Detecção de padrões de SQLi ou XSS nos logs do WAF ou Nginx -> Alerta de Tentativa de Injeção/Cross-Site Scripting.
- **Acesso Incomum ao DB:** Acesso ao banco de dados de IPs não autorizados ou horários incomuns (PostgreSQL logs) -> Alerta de Acesso Suspeito ao DB.
- **Atividade de Usuário Privilegiado:** Comandos `sudo` ou acesso a arquivos críticos por usuários não autorizados (SO logs) -> Alerta de Atividade Privilegiada Suspeita.
- **Erros de Aplicação Anormais:** Picos de erros 5xx na aplicação (Nginx/App logs) -> Alerta de Indisponibilidade/Problema na Aplicação.

### 4.4. KPIs/Metrics
- **MTTD (Mean Time To Detect):** Tempo médio para detectar um incidente de segurança. Meta: Reduzir para menos de 1 hora.
- **MTTR (Mean Time To Respond):** Tempo médio para responder e resolver um incidente. Meta: Reduzir para menos de 4 horas.
- **Tentativas Bloqueadas:** Número de ataques bloqueados pelo WAF e outras defesas. Meta: Aumentar a taxa de bloqueio de ataques conhecidos.
- **% Cobertura de Logs:** Percentual de sistemas e aplicações críticos que estão enviando logs para o SIEM. Meta: 100% para componentes críticos (Nginx, App, DB, WAF).

---

## 5. Resposta a Incidentes (NIST IR)

Um plano de Resposta a Incidentes (IR) eficaz é fundamental para minimizar o impacto de eventos de segurança. A LojaZeta adotará um processo simplificado baseado no framework NIST IR, adaptado à sua realidade de equipe e orçamento.

### 5.1. Fases do NIST IR

- **Detecção:** Identificação de um evento de segurança. Fontes de detecção incluem alertas do SIEM, logs de sistema, relatórios de usuários, e ferramentas de segurança (WAF, IDS/IPS).
  - *Exemplo:* Alerta de múltiplas tentativas de login falhas no `/login`.

- **Análise:** Avaliação do evento para determinar se é um incidente real, sua natureza, escopo e impacto. Coleta de informações adicionais e correlação de dados.
  - *Exemplo:* Confirmar que as tentativas de login falhas vêm de múltiplos IPs e que um padrão de ataque de força bruta está em andamento.

- **Contenção:** Ações para limitar o escopo e o impacto do incidente. Pode ser de curto prazo (ex: bloquear IP malicioso no WAF) ou de longo prazo (ex: isolar servidor comprometido).
  - *Exemplo:* Bloquear o IP de origem do ataque no WAF e no firewall do servidor.

- **Erradicação:** Remoção da causa raiz do incidente e de quaisquer componentes maliciosos. Isso pode incluir a remoção de malware, correção de vulnerabilidades, e restauração de sistemas.
  - *Exemplo:* Se o ataque foi bem-sucedido, identificar e corrigir a vulnerabilidade que permitiu o acesso, remover contas de usuário não autorizadas, e restaurar dados de backups limpos.

- **Recuperação:** Restauração dos sistemas e serviços afetados para a operação normal. Isso inclui validação da integridade dos sistemas e monitoramento contínuo.
  - *Exemplo:* Colocar os sistemas de volta online, verificar a funcionalidade e a segurança, e monitorar por qualquer atividade incomum.

- **Lições Aprendidas:** Análise pós-incidente para identificar o que funcionou bem, o que pode ser melhorado, e atualizar políticas, procedimentos e ferramentas. Documentação do incidente.
  - *Exemplo:* Revisar o incidente de força bruta, atualizar as regras do WAF, fortalecer as políticas de senha, e treinar a equipe sobre novos padrões de ataque.

### 5.2. Runbooks (Procedimentos Simples e Claros)
Para os incidentes mais comuns e críticos, serão desenvolvidos runbooks simplificados, fornecendo um guia passo a passo para a equipe de operações. Estes runbooks serão anexados à proposta e cobrirão:
- **SQLi (SQL Injection):** Detecção, contenção (bloqueio de IP/WAF), análise de logs, e erradicação (correção de código/restauração).
- **XSS (Cross-Site Scripting):** Detecção, contenção (bloqueio de IP/WAF), análise de logs, e erradicação (correção de código).
- **Brute-Force em /login:** Detecção (alertas SIEM), contenção (bloqueio de IP/WAF, rate limiting), e análise de logs.
- **Indisponibilidade da Aplicação:** Detecção (monitoramento de status/erros 5xx), análise de logs (Nginx/App), e recuperação (reinício de serviços/escalabilidade).

---

## 6. Recomendações (80/20) e Roadmap (30/90/180 dias)

As recomendações a seguir são priorizadas com base no princípio 80/20, focando em quick wins e ações de maior impacto com menor esforço, e um roadmap para os próximos 30, 90 e 180 dias.

### 6.1. Quick Wins (30 dias)
- **Implementar WAF/CRS:** Configurar um WAF (ex: ModSecurity com OWASP CRS ou serviço de WAF em nuvem) na frente do Nginx para mitigar SQLi, XSS e brute-force. (Responsável: Ops)
- **Centralizar Logs Essenciais:** Utilizar Filebeat/rsyslog para coletar logs de Nginx, aplicação Node.js (erros e autenticação) e PostgreSQL (erros e acessos) para um servidor centralizado (ex: instância EC2 com ELK Stack básico). (Responsável: Ops)
- **Hardening Básico de Servidores:** Desabilitar serviços desnecessários, configurar firewalls de host (ufw) e garantir permissões mínimas em arquivos críticos. (Responsável: Ops)
- **Testes de Restauração de Backups:** Realizar o primeiro teste de restauração de backups do PostgreSQL para validar a integridade. (Responsável: Ops)
- **MFA para Acesso Administrativo:** Implementar autenticação multifator para acesso SSH e painéis de controle da nuvem. (Responsável: Ops)

### 6.2. Médio Prazo (90 dias)
- **Configurar SIEM Mínimo Viável:** Desenvolver regras de correlação e alertas para os use cases prioritários (brute-force, SQLi/XSS, acesso incomum ao DB, picos de erro 5xx). (Responsável: Ops/Devs)
- **Segmentação de Rede:** Criar sub-redes privadas para DB e aplicação, e configurar Security Groups/Network ACLs para restringir o tráfego. (Responsável: Ops)
- **Revisão de Código Focada em Segurança:** Realizar uma revisão inicial do código da aplicação Node.js para identificar e corrigir vulnerabilidades comuns (ex: injeção, XSS). (Responsável: Devs)
- **Gerenciamento de Dependências:** Implementar ferramenta para monitorar e atualizar dependências da aplicação Node.js. (Responsável: Devs)

### 6.3. Longo Prazo (180 dias)
- **Implementar IDS/IPS:** Avaliar e implementar um IDS/IPS para detecção e prevenção de intrusões mais avançadas. (Responsável: Ops)
- **Programa de Conscientização em Segurança:** Treinar a equipe (Devs e Ops) sobre as melhores práticas de segurança e o processo de resposta a incidentes. (Responsável: Consultor/Ops)
- **Automação de Resposta a Incidentes:** Automatizar algumas ações de contenção (ex: bloqueio automático de IPs maliciosos via WAF/firewall). (Responsável: Ops)
- **Criptografia de Dados em Repouso:** Implementar criptografia para o banco de dados PostgreSQL. (Responsável: Ops)
- **Simulações de Incidentes:** Realizar exercícios de simulação de incidentes para testar a eficácia do plano de IR e dos runbooks. (Responsável: Consultor/Ops/Devs)

### 6.4. Plano 80/20
As recomendações acima seguem o princípio 80/20, onde 20% das ações (quick wins) trarão 80% da redução de risco inicial. O foco está em:
- **Proteção de Perímetro:** WAF para ataques web.
- **Visibilidade:** Centralização de logs e SIEM básico.
- **Resiliência:** Testes de backup e hardening básico.
- **Prevenção:** MFA e revisão de código.

---

## 7. Riscos, Custos e Assunções

A implementação das recomendações propostas envolve certos riscos, custos e assunções que devem ser considerados pela LojaZeta.

### 7.1. Riscos
- **Recursos Limitados:** A equipe pequena (2 devs, 1 ops) pode ter dificuldade em absorver e implementar todas as recomendações no prazo estabelecido.
- **Orçamento:** Embora as soluções propostas priorizem o custo-benefício, a aquisição de ferramentas (WAF, SIEM) e a possível contratação de consultoria externa podem exceder o orçamento limitado.
- **Curva de Aprendizagem:** A equipe pode precisar de treinamento para operar e manter novas ferramentas e processos de segurança.
- **Falsos Positivos/Negativos:** A configuração inicial do WAF e do SIEM pode gerar falsos positivos (alertes indevidos) ou falsos negativos (ataques não detectados), exigindo ajustes contínuos.
- **Interrupção de Serviço:** Alterações na infraestrutura (ex: segmentação de rede, implementação de WAF) podem causar interrupções temporárias no serviço se não forem planejadas e testadas adequadamente.

### 7.2. Custos
- **Ferramentas:** Licenças ou custos de serviços para WAF (se não for open-source), SIEM (se for solução paga ou custos de infraestrutura para open-source como ELK).
- **Consultoria/Treinamento:** Custos associados à consultoria para implementação inicial e treinamento da equipe.
- **Recursos de Nuvem:** Aumento de custos de infraestrutura para hospedar o SIEM, WAF (se for em instância dedicada) e armazenamento de logs.
- **Tempo da Equipe:** O tempo dedicado pela equipe de Devs e Ops para implementação e manutenção das soluções de segurança.

### 7.3. Assunções
- **Apoio da Liderança:** A liderança da LojaZeta está comprometida com a melhoria da segurança e apoiará as iniciativas propostas.
- **Disponibilidade da Equipe:** A equipe de Devs e Ops terá tempo dedicado para colaborar na implementação das recomendações.
- **Acesso à Infraestrutura:** O consultor terá acesso adequado à infraestrutura de nuvem e aos sistemas para realizar as configurações e análises necessárias.
- **Dados de Log:** Os logs essenciais (Nginx, App, DB, SO) estão disponíveis e podem ser coletados e centralizados.
- **Backups Funcionais:** Os backups existentes são válidos e podem ser restaurados, embora precisem de testes de validação.

---

## 8. Conclusão

A LojaZeta, ao adotar as recomendações apresentadas nesta proposta, estará apta a fortalecer significativamente sua postura de segurança cibernética. A implementação de uma arquitetura de defesa em camadas, um sistema de monitoramento e SIEM mínimo viável, e um plano de resposta a incidentes baseado no NIST IR, permitirá à empresa proteger seus ativos, detectar ameaças proativamente e responder de forma eficaz a eventuais incidentes.

### 8.1. Próximos Passos
1. **Reunião de Alinhamento:** Discutir esta proposta com a liderança e equipe técnica da LojaZeta para esclarecer dúvidas e obter aprovação.
2. **Planejamento Detalhado:** Elaborar um plano de projeto detalhado para cada fase do roadmap, com cronogramas e recursos específicos.
3. **Início da Implementação:** Começar com os quick wins (30 dias) para gerar valor rapidamente e construir momentum.

### 8.2. Critérios de Sucesso
- **Redução de Incidentes:** Diminuição do número de incidentes de segurança críticos e do tempo de inatividade causado por eles.
- **Melhora nos KPIs de Segurança:** Redução do MTTD e MTTR, aumento da cobertura de logs e da taxa de bloqueio de ataques.
- **Conscientização da Equipe:** Aumento do conhecimento e engajamento da equipe em práticas de segurança cibernética.
- **Resiliência Operacional:** Capacidade da LojaZeta de manter suas operações de e-commerce seguras e disponíveis, mesmo diante de ameaças cibernéticas.

---

## Anexos

### Diagrama de Arquitetura de Defesa
O diagrama `diagrama.png` (gerado a partir de `diagrama.mmd`) ilustra a arquitetura de defesa em camadas proposta.

