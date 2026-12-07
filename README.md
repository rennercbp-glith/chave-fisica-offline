# Sem Wi-Fi, sem Bluetooth, sem NFC — 100% offline, de baixo custo e com proteção criptográfica. (Arquitetura v6)

## 1. Resumo Executivo e Proposta de Valor
O projeto propõe um **token de autenticação físico, dedicado e 100% offline** (compacto, de bolso ou chaveiro, com visual direto e simplicidade tátil), funcionando como uma **evolução simples e independente dos antigos tokens físicos de banco**.

O diferencial central está em unir **simplicidade para o usuário**, **baixo custo de fabricação** e **segurança sem rede**: em vez de depender de aplicativos no mesmo aparelho, sensores instáveis, Bluetooth, NFC ou conexão com a internet, o sistema parte de uma **inicialização manual própria do usuário**, avançando por uma **sequência encadeada** com **uso único (queima)** após cada validação. Os detalhes técnicos e os parâmetros da inicialização ficam reservados para apresentação sob interesse real.

---

## 2. O Problema que o Produto Resolve
* **Exposição de ambiente único:** Autenticação concentrada apenas no smartphone deixa o fator de segurança no mesmo ambiente exposto a falhas ou comprometimento do aparelho.
* **Complexidade de hardware e alto custo:** Dispositivos com sensores de movimento, telas sensíveis ao toque, módulos sem fio ou recarga constante encarecem a produção e criam mais pontos de falha.
* **Risco de reutilização (*Replay Attacks*):** Códigos sem controle estrito de consumo ou queima após o uso podem ser reaproveitados se interceptados ou lidos indevidamente.

---

## 3. Conceito Operacional (Núcleo Validado no POC v6)
O motor do sistema foi validado em Prova de Conceito (POC) em torno de quatro ideias centrais:

1. **Inicialização Manual (Ponto Zero):**
   * Na ativação, o próprio usuário define o ponto de partida de forma manual e isolada, sem depender de sensores ativos durante o uso comum.
2. **Encadeamento Progressivo:**
   * A partir do ponto inicial, a geração avança passo a passo de forma previsível entre gerador e validador, sem exigir lista salva de senhas nem relógio contínuo.
3. **Uso Único, Queima e Margem de Avanço:**
   * Cada código validado é consumido e invalidado para evitar repetição, mantendo no validador uma margem controlada caso o usuário gere um código, se distraia e avance para o seguinte antes de concluir.
4. **Independência de Relógio na Validação:**
   * A geração e a validação do código não exigem hora em tempo real nem relógio interno no aparelho; data e hora ficam restritas ao **registro histórico da transação** (comprovante e auditoria).

---

## 4. Separação de Papéis: Aparelho vs. Validador

| Componente | Função no Ecossistema | O que NÃO exige |
| :--- | :--- | :--- |
| **Aparelho Físico (Gerador)** | Mantém o ponto inicial, avança a sequência em memória não volátil e exibe o código ao apertar o botão. | Internet, Wi-Fi, Bluetooth, NFC, GPS, sensores de movimento ou cabo USB. |
| **Celular / Sistema (Validador)** | Confere o código na sequência, aplica a margem de avanço e registra o consumo após o uso. | Comunicação direta com o token ou armazenamento prévio de códigos. |

---

## 5. Ciclo de Vida Operacional (Entrega, Ativação e Revogação)

### A. Entrega e Vinculação (Onboarding)
1. **Envio inerte:** O aparelho sai sem vínculo ativo com a conta; se extraviado no caminho, não dá acesso a nada.
2. **Amarração de hardware:** No ambiente já autenticado do usuário, o identificador único do aparelho é vinculado à conta.
3. **Alinhamento inicial offline:** Sem rede ou cabos, o usuário realiza o alinhamento inicial entre gerador e validador para selar o vínculo.

### B. Uso Diário e Troca de Bateria
* **Simplicidade no uso:** O visor fica apagado quando não está em uso; ao apertar o botão, o aparelho gera e exibe o código para o usuário informar no sistema ou aplicativo.
* **Energia simples e durável:** Pode usar uma **bateria moeda comum** (sem necessidade de recarga USB), economizando energia ao ficar apagado até o acionamento manual.
* **Memória não volátil na troca de bateria:** Como o estado da sequência é salvo em **memória não volátil** (que mantém os dados mesmo sem energia), se a bateria acabar e for trocada, o aparelho volta e continua exatamente de onde parou, sem perder o fio.

### C. Perda, Roubo ou Quebra (Offboarding e Recuperação)
* **Roubo ou perda apenas do aparelho:** O usuário solicita a **desvinculação** do identificador na conta ou empresa, invalidando aquele vínculo.
* **Perda ou troca apenas do celular:** Após a verificação de identidade do titular pela plataforma ou banco, o vínculo antigo é revogado e uma **nova inicialização** é feita.
* **Tentativa de cruzamento entre pessoas:** Um gerador de uma conta não se conecta à conta ou identidade de outra pessoa sem a validação legítima e o vínculo correspondente.

---

## 6. Diferenciais e Demonstração (Simplicidade de Ponta a Ponta)
* **Fabricação simples e barata:** Componentes básicos, sem antenas ou sensores complexos, reduzindo custo unitário e facilitando escala ou distribuição.
* **Simples para o usuário:** Sem configurações difíceis nem dependência de sinal no momento de gerar o código — basta apertar o botão, ver o código e validar.
* **Separação clara de responsabilidades:** O produto entrega o **aparelho gerador + a regra de sequência**; as empresas implementam no sistema delas a validação, a margem de avanço, a queima e os fluxos de vínculo e revogação.

---

## 7. Status Atual e Próximos Passos
* **Status atual:** `POC v6` funcional validando a inicialização manual, o encadeamento da sequência e o bloqueio de códigos reutilizados (com detalhes técnicos reservados).
* **Próximos passos:**
  1. **Refinar a demonstração:** Deixar clara na apresentação a diferença entre o motor do POC, a simplicidade e o baixo custo do hardware e o papel do sistema validador.
  2. **Organizar o registro do projeto:** Manter anotações, versões e datas reunidas antes de apresentar a terceiros (sempre com dados de teste).
  3. **Explorar parcerias e prototipagem:** Conversar com parceiros técnicos, fintechs ou hubs de inovação para avaliar o primeiro protótipo físico simples e seguro.
