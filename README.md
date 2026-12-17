# Documentação Técnica: Ferramentas de Diagnóstico e Monitoramento — WePurple Lab
**Aluno:** Adriano Soares  
**Unidade Curricular:** UC4  

---

## 1. Wireshark
* **Categoria:** Análise de tráfego

* **Qual é a finalidade da ferramenta?**
  Capturar e inspecionar pacotes de dados que trafegam na rede em tempo real ou em arquivos de captura (`.pcap`), permitindo analisar protocolos desde a camada física até a camada de aplicação.

* **Que tipo de falha ela ajuda a identificar?**
  Latência em consultas específicas (como demora na resolução DNS), retransmissões de pacotes, perda de dados, falhas de handshake TCP e gargalos de comunicação entre cliente e servidor.

* **Como funciona?**
  Opera colocando a interface de rede em modo promíscuo para interceptar todos os quadros (frames) transmitidos no segmento, decodificando os cabeçalhos e o conteúdo (payload) de cada protocolo (Ethernet, IP, UDP, TCP, DNS, HTTP/HTTPS).

* **Quais informações apresenta?**
  Timestamps (tempo exato de envio e resposta em milissegundos/segundos), endereços IP de origem e destino, portas lógicas, protocolos utilizados, flags de controle e alertas automáticos de anomalias de rede.

* **Como interpretar essas informações?**
  Através da aplicação de filtros de exibição (como `dns` ou `udp.port == 53`) e da comparação do tempo (delta time) entre a requisição (`Standard query`) e a resposta (`Standard query response`), identificando onde ocorre a espera ou se há repetição de pacotes.

* **Em qual chamado da WePurple ela poderia ser utilizada?**
  **Chamado WP-1041 (Demora na primeira consulta):** Na estação `ADM-01`, o Wireshark permite filtrar a amostra de tráfego, comprovar que o estabelecimento TCP levou apenas `5 ms`, mas a consulta DNS sobre transporte **UDP** levou `1,020 s` com repetição de pacotes, isolando a causa da lentidão no primeiro acesso ao portal.

* **Quais são suas limitações?**
  Não decifra o conteúdo de tráfego criptografado (como HTTPS/TLS) sem as chaves privadas da sessão; exige conhecimento técnico avançado de redes para leitura dos pacotes; não atua de forma preventiva (apenas reativa/investigativa).

* **Quais cuidados e autorizações são necessários?**
  Necessita de autorização formal da liderança de TI e conformidade com a LGPD, pois a captura de pacotes pode expor credenciais ou dados sensíveis trafegando em texto claro na rede corporativa.

* **Qual é seu licenciamento?**
  Software livre e de código aberto (Open Source), distribuído sob a licença **GNU GPLv2**.

* **Quais fontes foram consultadas?**
  * Documentação oficial do Wireshark: `https://wireshark.org`
  * Relatório de Atendimento WePurple Lab: `WP-1041`

---

## 2. Zabbix
* **Categoria:** Monitoramento de infraestrutura

* **Qual é a finalidade da ferramenta?**
  Monitorar continuamente a disponibilidade, o desempenho e o consumo de recursos de servidores, switches, links e serviços críticos da rede.

* **Que tipo de falha ela ajuda a identificar?**
  Picos anormais de processamento (CPU), saturação de banda, perda de pacotes, aumento brusco de latência, queda de interfaces de rede e indisponibilidade de servidores.

* **Como funciona?**
  Coleta métricas periodicamente por meio de agentes instalados nos hosts (Zabbix Agent) ou protocolos padrão como SNMP e ICMP, comparando os valores coletados com linhas de base e disparando gatilhos (triggers) quando os limites são ultrapassados.

* **Quais informações apresenta?**
  Gráficos históricos correlacionados (CPU, memória, tráfego de interface, latência), mapas de rede, status de disponibilidade (Up/Down) e painéis de incidentes classificados por severidade.

* **Como interpretar essas informações?**
  Comparando os gráficos do horário do incidente com o comportamento histórico normal (linha de base) e cruzando métricas simultâneas (ex.: aumento de uso de disco/rede junto com aumento de latência) para identificar processos concorrentes.

* **Em qual chamado da WePurple ela poderia ser utilizada?**
  **Chamado WP-1042 (Lentidão no horário de pico):** O Zabbix evidencia o pico conjunto às **10h15**, onde a ocupação de recursos atingiu **99%** acompanhada de perda de pacotes e latência no setor Comercial, permitindo correlacionar o gargalo com a execução de uma rotina de Backup em horário comercial. *(Também aplicável ao **WP-1048** para alertar imediatamente sobre a queda da interface do servidor `10.4.10.2`).*

* **Quais são suas limitações?**
  Não realiza inspeção profunda de pacotes (DPI); requer planejamento e ajuste fino de limites (thresholds) para evitar excesso de falsos positivos; depende da rede estar funcional para enviar alertas remotos.

* **Quais cuidados e autorizações são necessários?**
  Requer credenciais administrativas para instalação dos agentes, configuração segura de SNMPv3 (com autenticação e criptografia) e liberação controlada das portas `10050` e `10051` no firewall interno.

* **Qual é seu licenciamento?**
  Software livre e de código aberto (Open Source), sob a licença **AGPLv3**.

* **Quais fontes foram consultadas?**
  * Manual oficial do Zabbix: `https://zabbix.com`
  * Relatórios de Atendimento WePurple Lab: `WP-1042` e `WP-1048`

---

## 3. Wazuh (SIEM / EDR)
* **Categoria:** Monitoramento de segurança / Detecção de ameaças

* **Qual é a finalidade da ferramenta?**
  Fornecer visibilidade de segurança, detecção de intrusões (HIDS), monitoramento de integridade de arquivos e resposta a incidentes em estações de trabalho e servidores.

* **Que tipo de falha ela ajuda a identificar?**
  Tentativas de força bruta, autenticações recusadas, acessos fora do horário de expediente, movimentação lateral, leitura ou exfiltração atípica de arquivos e alterações não autorizadas no sistema.

* **Como funciona?**
  Um agente leve instalado nas estações coleta logs do sistema operacional (Windows Event Logs, Syslog), monitora o acesso a diretórios críticos e envia os eventos para um servidor central, que cruza os dados com regras de correlação de ameaças.

* **Quais informações apresenta?**
  Linha do tempo detalhada de eventos de segurança, IDs de eventos de logon/logoff, usuário envolvido, estação de origem, alertas de acesso a arquivos sensíveis e nível de criticidade do incidente.

* **Como interpretar essas informações?**
  Analisando a sequência cronológica dos eventos (correlação): múltiplas falhas de autenticação seguidas de um login bem-sucedido fora do turno habitual do colaborador e leitura incomum de documentos indicam forte suspeita de uso indevido ou comprometimento de conta.

* **Em qual chamado da WePurple ela poderia ser utilizada?**
  **Chamado WP-1039 (Alerta de acesso incomum):** Na estação `FIN-03` (Financeiro), a ferramenta registra a linha do tempo completa: agente ativo às `08h35`, **quatro autenticações recusadas** às `08h41`, sessão iniciada fora do turno às `08h49` (turno confirmado para `13h`) e leitura atípica de documentos às `08h52`, fundamentando o isolamento imediato da máquina para contenção.

* **Quais são suas limitações?**
  Gera um volume muito alto de logs que exige armazenamento robusto e triagem analítica; não substitui um firewall de perímetro; regras mal calibradas podem gerar ruído operacional.

* **Quais cuidados e autorizações são necessários?**
  Exige governança rígida de acesso aos logs (princípio do menor privilégio), preservação da cadeia de custódia durante incidentes (não apagar registros antes da análise) e conformidade com políticas internas de privacidade e auditoria.

* **Qual é seu licenciamento?**
  Software livre e de código aberto (Open Source), licenciado sob **GNU GPLv2**.

* **Quais fontes foram consultadas?**
  * Documentação oficial do Wazuh: `https://wazuh.com`
  * Relatório de Atendimento WePurple Lab: `WP-1039`
