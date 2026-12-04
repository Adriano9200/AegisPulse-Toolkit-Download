# 📘 Guia do Usuário e Modo Trial — AegisPulse IT Toolkit v6.1.0 Enterprise

**Diagnóstico • Automação • Inteligência — 100% Portátil (Zero Instalação)**

---

## 1. Como Iniciar e Usar o Modo Trial

1. Baixe o executável **`AegisPulse-Toolkit-v6.1.0.exe`** na página de Releases oficiais.
2. Execute o arquivo preferencialmente como **Administrador** para habilitar leitura SMART física completa, operações de disco, rotinas de rede, **SCCM/MECM** e **Active Directory**.
3. O servidor local inicia e abre a interface automaticamente no navegador.
4. Na tela de acesso, selecione **Entrar no Modo Trial** para utilizar até **5 diagnósticos completos gratuitos**, sem necessidade de cadastro ou instalação de Python na máquina atendida.

---

## 2. Duas Edições no Mesmo Executável

O **AegisPulse IT Toolkit v6.1.0** ajusta interface, relatórios e saída da Inteligência Artificial conforme o tipo de licença ativada:

* **Edição PRO Tech (`AEGIS-PRO` — Bancada e Autônomos):**
  * Ideal para assistência técnica, manutenção em bancada e atendimento a clientes finais.
  * Suporta personalização **White-Label** com nome da assistência/empresa, técnico responsável, telefone/WhatsApp, e-mail e documento (CNPJ/CPF) no cabeçalho e no rodapé dos laudos HTML e PDF.
  * Gera parecer técnico acessível e orientado ao cliente final.
* **Edição Corporativa (`AEGIS-CORP` — Service Desk e Field Service, 1, 5 ou 15 técnicos):**
  * Voltada a equipes internas de TI, Service Desk N2/N3 e operações de campo.
  * Reorganiza o menu priorizando **Corporativo (SCCM & AD)**, **Softwares & Implantação** e **Manutenção, Limpeza & M365**, sem exibição de chamadas comerciais.
  * Permite registrar dados de chamado (**Nº do Chamado / Ticket**, **Patrimônio**, **Unidade / Setor / Sala** e **Analista Executor**) no laudo e orienta a IA a produzir **Nota de Encerramento de Chamado (ITSM / Service Desk)**.

---

## 3. Personalização White-Label e Contexto ITSM nos Laudos

### Configurando White-Label (PRO Tech)
1. Acesse a aba de **IA Local, Gemini & Grok** e localize o bloco **Personalização White-Label do Laudo**.
2. Preencha os campos de identificação da sua operação (empresa/assistência, técnico responsável, telefone/WhatsApp, e-mail e documento).
3. Salve as configurações locais: os próximos laudos HTML e PDF passarão a exibir a marca configurada no cabeçalho, no rodapé e na assinatura do parecer.

### Preenchendo Contexto de Chamado (Corporativo / ITSM)
1. Na aba de **Relatórios & Logs HTML**, preencha os campos de **Contexto de Chamado / Service Desk (ITSM)** antes de exportar o laudo ou gerar a análise de IA.
2. O relatório HTML e o PDF nativo incorporam o bloco de rastreabilidade do chamado junto aos dados técnicos da estação.

---

## 4. Quadro Comparativo "Antes vs. Depois" no HTML e PDF

Quando o histórico local em SQLite possui **duas ou mais avaliações** registradas para o mesmo equipamento (`machine_uuid`), a geração do laudo HTML e do PDF executivo inclui automaticamente a seção **Evolução Técnica: Antes vs. Depois**:

* Exibe a pontuação e a classificação da avaliação anterior versus a avaliação atual, com o saldo de variação em pontos (`+X.X pts` ou variação negativa) e a tendência apurada.
* Destaca achados que passaram de pendentes para **Resolvidos** entre as coletas, além de novos alertas caso surjam na medição mais recente.
* Mantém o cabeçalho principal com o **Health Score** e os principais indicadores já na primeira página do laudo.

---

## 5. Verificador Automático de Atualizações

* Após o acesso na interface, a aplicação consulta em segundo plano a última Release publicada do repositório oficial com cache local e falha silenciosa quando o ambiente estiver offline ou atrás de proxy.
* Quando houver uma versão superior disponível, um aviso discreto aparece na barra superior com link direto para o download da nova release.

---

## 6. Suporte e Licenciamento

* **Desenvolvedor:** Adriano Barboza
* **WhatsApp:** [+55 61 98515-8434](https://wa.me/5561985158434?text=Ol%C3%A1%20Adriano%20Barboza!%20Preciso%20de%20ajuda%20com%20o%20AegisPulse%20v6.1.0.)
* **E-mail:** adriano9200@gmail.com
