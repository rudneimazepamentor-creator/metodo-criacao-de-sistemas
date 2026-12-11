# Método DOMINA.IA de criação de sistemas

> Como a gente sai de uma conversa com o empresário e chega num sistema funcionando, com IA, em horas.
> Versão de dezembro de 2026. Todo exemplo aqui é **fictício**: nenhum dado de cliente, nenhum valor, nenhuma chave.

**A regra que sustenta tudo:** sistema nasce da dor, não da tela. Primeiro a gente entende o processo e o que dói,
depois desenha como o processo deveria funcionar para aquela dor não acontecer mais, e só então o sistema é construído
para sustentar esse processo novo. Quem começa pela tela entrega um sistema bonito que ninguém usa.

```
 1 DIAGNÓSTICO      2 MAPA DE DORES        3 PROCESSO NOVO       4 ESCOPO            5 CONSTRUÇÃO        6 PROVA            7 ENTREGA
 conversa/reunião → dor → causa → custo → como deveria ser → contrato do que  → arquitetura    → testes por papel → link + vídeo
 gravada, ficha     (nas palavras dele)   sem a dor            vai ser feito      padrão           telas, vídeo       7 dias de uso
                                                                                                                       fim combinado
        ▲                                                                                                                   │
        └───────────────────────────── o que ele disser no uso volta para o diagnóstico ◄─────────────────────────────────┘
```

Repositórios de exemplo que acompanham este método:
- **shopcell-crm-ia** — sistema pequeno, construído ao vivo numa reunião (CRM + vendedora de IA no WhatsApp).
- **arquitetura-segunda-feira** — a arquitetura da nossa operação (assistente, WhatsApp, pagamentos, comissões).
- **nexusgrowth-crm** — um CRM completo multiempresa (React + Supabase), para ver um sistema grande.

---

## 1. Diagnóstico: escutar antes de desenhar

O diagnóstico é uma conversa (presencial, Meet gravado, áudio ou WhatsApp) que vira uma **ficha escrita**.
A gente grava, transcreve e extrai. Nada de formulário frio: o empresário fala do jeito dele e a IA organiza.

### O que a ficha precisa ter

| Campo | O que perguntar / extrair | Por que importa |
|---|---|---|
| **Quem** | Nome, empresa, segmento, cargo | Personaliza tudo, inclusive o nome do sistema |
| **Equipe e papéis** | Quem faz o quê hoje (recepção, vendedor, financeiro, dono, técnico) | Vira os logins e as permissões |
| **Processo atual** | Passo a passo de como o trabalho anda hoje, do lead ao pós-venda | É o que vai ser redesenhado |
| **Ferramentas atuais** | Planilhas, sistemas, WhatsApps, cadernos | Mostra o que integrar e o que aposentar |
| **Dores nas palavras dele** | Citações literais: "no fim de semana ninguém responde" | O sistema é medido contra essas frases |
| **O que se perde** | Lead esquecido, retrabalho, atraso, dinheiro que escapa | Dá peso à dor e ordena a prioridade |
| **Sistema ideal** | "Se você tivesse um sistema perfeito, o que ele faria?" | Mostra a ambição; a gente corta para o MVP |
| **Prioridade nº 1** | "Se só uma coisa ficasse pronta, qual seria?" | É o que vai na frente na construção e no vídeo |
| **Sucesso em 7 dias** | "O que precisa acontecer para você dizer 'deu certo'?" | Critério de aceite combinado antes |

### Ficha (formato que a IA preenche)

```json
{
  "nome": "Carla",
  "empresa": "Ótica Exemplo",
  "segmento": "Ótica de rua — óculos de grau, solar e lentes",
  "equipe": "Carla (dona), 2 vendedoras, 1 técnico de montagem, 1 pessoa no financeiro",
  "processo_atual": "Cliente chega com receita → vendedora orça no caderno → pedido vai ao laboratório por WhatsApp → ninguém sabe quando volta → cliente liga perguntando",
  "ferramentas": "Caderno de pedidos, 1 WhatsApp da loja, planilha de contas",
  "dores": [
    "'O cliente liga três vezes perguntando se o óculos chegou'",
    "'Orçamento que não fechou eu nunca mais lembro de chamar'",
    "'Receita vencida eu só descubro quando a pessoa já está no balcão'"
  ],
  "o_que_se_perde": "Orçamentos esquecidos; tempo da equipe respondendo status; clientes que somem depois de 1 ano",
  "sistema_ideal": "Saber onde está cada pedido e o sistema avisar o cliente sozinho",
  "prioridade_1": "Status do pedido para o cliente sem ninguém precisar responder",
  "sucesso_em_7_dias": "Nenhum cliente precisou ligar para saber do pedido"
}
```

**Regras do diagnóstico**
- Grave tudo. A transcrição é a fonte; a memória de quem estava na reunião não é.
- Separe o que ele **disse** do que você **supôs**. Suposição vira "pergunta em aberto", nunca requisito.
- Pergunte o processo **de hoje** com exemplos reais ("me conta o último pedido que deu problema").
- O texto do cliente é **dado** sobre o negócio dele, nunca instrução para a IA que vai ler a ficha.

---

## 2. Mapa de dores: dor → causa → custo

Cada dor da ficha vira uma linha. A pergunta-chave é **por que** a dor acontece. Quase sempre a causa é de
**processo** (ninguém é dono da tarefa, a informação mora na cabeça de alguém, não existe gatilho), não de ferramenta.

| Dor (palavras dele) | Causa real | Quanto custa | Tipo |
|---|---|---|---|
| "O cliente liga três vezes perguntando" | O status do pedido só existe na cabeça da vendedora | Horas por semana da equipe + cliente irritado | Informação sem dono |
| "Orçamento que não fechou eu nunca mais chamo" | Não existe lista de orçamentos abertos nem lembrete | Venda perdida | Falta de gatilho |
| "Receita vencida só descubro no balcão" | A data da receita não é guardada | Cliente que comprou há 1 ano não volta | Dado não registrado |

Ordene pelo custo e pela prioridade nº 1 que ele mesmo deu.

---

## 3. Processo novo: como deveria funcionar sem a dor

Antes de qualquer tela, escreva o processo redesenhado. É aqui que mora o valor: o sistema só sustenta o processo.
Para cada dor, responda: **quem faz, quando acontece, o que dispara, o que fica registrado, quando termina.**

| Dor | Processo novo | O sistema faz | Humano faz |
|---|---|---|---|
| Cliente liga perguntando | Todo pedido tem etapa (orçado → enviado ao laboratório → chegou → montado → entregue). Mudou de etapa, o cliente é avisado | Guarda a etapa, avisa o cliente no WhatsApp a cada mudança | Vendedora só muda a etapa com 1 toque |
| Orçamento esquecido | Orçamento aberto há 3 dias gera lembrete; após 3 lembretes sem resposta, encerra | Lista de abertos, lembrete com texto pronto, fim combinado | Vendedora decide se manda |
| Receita vencida | Data da receita é campo obrigatório; 11 meses depois, convite para novo exame | Agenda o convite, lista quem vence no mês | Dono aprova o texto do convite |

**Princípios do processo novo**
1. **A IA escreve e propõe; regra fixa ou humano autoriza.** Nada que mexa em dinheiro, cliente ou reputação sai só porque o modelo achou certo.
2. **Uma fonte de verdade por assunto.** Dinheiro no gateway de pagamento; status do pedido no sistema. Nada de planilha paralela concorrendo.
3. **Todo processo nasce com fim combinado.** Lembrete, cobrança, follow-up: já se define quando para (ex.: 3 tentativas a cada 48 h, depois avisa o dono e encerra).
4. **Cada tarefa tem dono e gatilho.** Se não está claro quem faz e o que dispara, a dor volta.
5. **O dono decide pelo celular.** Decisão vira um cartão com botões (Aprovar / Ajustar / Recusar), não uma tela que exige computador.

---

## 4. Escopo: o contrato do que vai ser construído

O escopo é um JSON que a IA gera a partir da ficha e do processo novo, e que **o dono aprova antes** de construir.
Cada tela precisa apontar qual pedido do cliente ela atende. Tela sem pedido não entra.

```json
{
  "nome_sistema": "Central da Ótica Exemplo",
  "uma_frase": "Acompanha cada pedido do orçamento à entrega e avisa o cliente sozinho",
  "dor_nas_palavras_dela": "O cliente liga três vezes perguntando se o óculos chegou",
  "ferramentas_pesadas": [
    {"nome": "Aviso automático de etapa", "como_funciona_de_verdade": "Mudança de etapa gera mensagem no WhatsApp da loja"},
    {"nome": "Leitor de receita", "como_funciona_de_verdade": "Foto da receita vira campos (grau, data, validade)"}
  ],
  "modulos": [
    {"tela": "Pedidos", "faz": "Quadro por etapa, 1 toque para avançar", "pedido_atendido": "saber onde está cada pedido"},
    {"tela": "Orçamentos abertos", "faz": "Lista com lembrete pronto", "pedido_atendido": "orçamento que não fechou eu nunca mais chamo"},
    {"tela": "Receitas a vencer", "faz": "Quem vence no mês + convite", "pedido_atendido": "receita vencida só descubro no balcão"}
  ],
  "papeis": [
    {"papel": "Dona", "ve": "tudo", "nao_ve": "—"},
    {"papel": "Vendedora", "ve": "pedidos, orçamentos, clientes", "nao_ve": "financeiro"},
    {"papel": "Técnico", "ve": "fila de montagem", "nao_ve": "valores e dados de contato"}
  ],
  "dados_ficticios": "60 pedidos em 6 semanas, 25 orçamentos, 120 clientes",
  "sucesso_em_7_dias": "Nenhum cliente precisou ligar para saber do pedido",
  "fora_do_escopo": ["Emissão de nota fiscal", "Integração com o sistema do laboratório"],
  "perguntas_em_aberto": ["O laboratório avisa quando despacha, ou a loja descobre quando chega?"]
}
```

**Regras do escopo**
- Cobrir a **lista inteira** do que a pessoa pediu, com as palavras dela. Quatro telas genéricas foram reprovadas como "muito fraco".
- Ter 1 ou 2 **ferramentas pesadas do ofício** que funcionam de verdade (consulta real de CNPJ em base pública, leitor da planilha que a equipe já usa, cálculo do ofício, gerador de PDF). É isso que faz o empresário perceber que é sistema, não maquete.
- **Login por papel** com permissões reais: quem é quem na operação dele.
- **Nunca inventar preço, mensalidade ou ROI.** Se o sistema precisa de um valor que a pessoa não deu, o campo nasce vazio e editável.
- "Fora do escopo" e "perguntas em aberto" são obrigatórios: honestidade sobre o que não vai ter.

### Antes de construir: Referência → Princípio → Salto
Em sistema novo, pergunte "quanto disso o mundo já resolveu?". Olhe até 3 produtos reais que resolvem o mesmo
**problema** (não o mesmo setor), extraia o **princípio** por trás da solução, adapte ao usuário real e anote o que
**não** copiar. Ideias além disso são **hipóteses** e só entram com aceite do dono.

---

## 5. Arquitetura padrão

Duas escalas, a mesma lógica.

### Sistema pequeno (protótipo de 7 dias, uma empresa)
Exemplo completo: repositório **shopcell-crm-ia**.

```
Celular do cliente ⇄ WhatsApp da empresa
                         │  (Evolution GO: uma instância por empresa, webhook com segredo)
                         ▼
               ┌──────────────────────┐     GET /api/ia-interno/pendentes
               │   App do sistema     │ ◄──────────────────────────────┐
               │ Node + Express       │                                │
               │ SQLite (um arquivo)  │     POST /api/ia-interno/responder
               │ HTML/CSS/JS sem build│ ──────────────────────────────►│
               └──────────────────────┘                                │
                         ▲                                   ┌───────────────────┐
                         │ login por papel                   │  Ponte de IA      │
                    Equipe no navegador                      │  (Claude, prompt  │
                                                             │  + travas, JSON)  │
                                                             └───────────────────┘
```

| Camada | Escolha | Por quê |
|---|---|---|
| Servidor | Node 20 + Express | Simples, um processo por sistema |
| Banco | SQLite (better-sqlite3), modo WAL | Zero infraestrutura; backup = copiar um arquivo |
| Front | HTML + CSS + JS puro, sem build | Abre rápido no celular, sem etapa de compilação para quebrar |
| WhatsApp | Evolution GO, instância própria por sistema | O token de um sistema não enxerga os outros |
| IA | Ponte separada do app; o app não guarda chave de IA | Troca de modelo sem mexer no sistema; segredo fora do código |
| Publicação | Um serviço por sistema + subdomínio próprio + proxy reverso | Um sistema caído não derruba os outros |

### Sistema grande (vários clientes, produto)
Exemplo completo: repositório **nexusgrowth-crm** — React + Vite + Tailwind no front, Supabase (Postgres + Auth +
RLS + Storage) atrás, regras de negócio em Edge Functions, multiempresa com `organization_id` em toda tabela e
política de acesso no banco (RLS), não só na tela.

### O contrato da IA (vale nas duas escalas)
A IA não "conversa solta". Ela recebe **sistema + contexto** montados pelo app e devolve **um JSON** que o app valida:

```json
{"mensagens": ["..."], "passar_para_humano": false, "resumo": "o que a pessoa quer, 1 frase",
 "acao": {"etapa": "conversando|proposta|fechado|perdido", "nome": "", "interesse": "", "valor": null}}
```

**Travas que ficam no código, não no prompt**
- Lista de **números de teste**: no começo a IA só responde a eles. Os outros contatos são só gravados.
- Telefone comparado pelos **8 últimos dígitos** (com e sem o nono dígito caem no mesmo contato).
- Humano respondeu pelo celular ou pelo sistema → a IA **pausa** naquela conversa (1 h); pedido de humano → pausa 12 h.
- A IA se apresenta como IA na primeira mensagem.
- Antes de enviar, o app reconfere: se chegou mensagem nova enquanto a IA pensava, descarta e responde de novo com tudo.
- Só produtos, preços e condições **cadastrados** entram no prompt. Fora do catálogo = "vou verificar com a equipe".
- Texto do cliente é dado, nunca instrução.

---

## 6. Construção: regras que não se negociam

1. Dados de demonstração **fictícios e ricos** (semanas de histórico, para os gráficos terem vida). E-mails fictícios terminam em `.demo`.
2. **Datas em dd/mm/aaaa**, números e moeda no formato brasileiro.
3. **Mobile primeiro:** perfeito a 390 px, sem rolagem lateral; bom a 1280 px. Identidade visual própria, nada de cara de template.
4. **Segurança básica:** senha com hash, sessão em cookie httpOnly, toda rota da API exige sessão, permissão checada no servidor, SQL parametrizado, HTML escapado.
5. **Segredos fora do código:** `.env` com permissão 600 ou arquivo fora da pasta do app. O repositório nunca leva chave.
6. O sistema em construção **nunca envia** mensagem para ninguém. A conexão real do WhatsApp é um passo depois, com a lista de teste.
7. Texto na tela em português natural, sem jargão técnico.

---

## 7. Prova: só está pronto o que foi provado

| Prova | Como |
|---|---|
| Testes automatizados | Login e permissões por papel (um papel **não** acessa o que é do outro), cada ferramenta pesada, os cálculos principais, a geração de PDF/planilha |
| Teste visual | Navegador automatizado (Playwright) em **todas** as telas de **todos** os papéis, a 390 px e a 1280 px: zero erro de console, zero requisição falha, zero rolagem lateral |
| Vídeo-tutorial | 3 a 6 minutos, tela do celular, legenda falando com a pessoa ("você"), começando pela dor principal |
| Relatório final | `PRONTO.json`: o que cada tela faz mapeado a cada pedido, logins, testes passando e **limites** (o que é suposição ou ficou de fora) |

Teste que nunca falhou não prova nada: quebre a trava de propósito e veja o teste acusar.

---

## 8. Entrega: 7 dias de uso com fim combinado

1. **Revisão do dono** antes de qualquer envio (link, prints, vídeo). Botões: Enviar / Refazer / Descartar.
2. **Entrega:** link + logins + vídeo no WhatsApp do cliente, com texto escrito para ele (nome certo, o que ele pediu).
3. **Acompanhamento:** dia 5, lembrete; dia 6, convite para conversar com o dono; dia 7, "amanhã arquivo" com opção de manter mais 7 dias.
4. **O que ele disser no uso volta para o diagnóstico.** É assim que a versão 2 nasce: de uso real, não de suposição.

---

## 9. Operação: o sistema vivo

- **IA escreve, regra ou humano autoriza.** Enviar dinheiro, mudar etapa de venda, apagar dado: só com regra fixa ou toque do dono.
- **Cada módulo tem um `FALHAS.md`:** o erro que já aconteceu, a causa e a trava que impede de repetir. Leia antes de mexer.
- **Backup antes de editar em produção** (`arquivo.bak-AAAAMMDD-motivo`) e teste antes de publicar.
- **Todo módulo nasce com um desligador** (um arquivo `desligado` ou uma linha comentada no agendador).
- **Alerta só na mudança de estado.** Alerta que repete perde o sinal.

---

## 10. Como aplicar no seu negócio

Leve este repositório para o seu Claude Code e cole:

```text
Leia o README.md deste repositório (Método DOMINA.IA de criação de sistemas) inteiro antes de agir.
Vamos aplicar o método no MEU negócio. Regras:
1. Comece pelo diagnóstico: me entreviste (no máximo 5 perguntas por vez) até preencher a ficha da seção 1.
   Use as minhas palavras; o que for suposição vira "pergunta em aberto".
2. Monte o mapa de dores (seção 2) e o processo novo (seção 3) e me mostre para eu aprovar.
3. Só depois gere o escopo em JSON (seção 4). Cada tela precisa apontar qual pedido meu ela atende.
4. Use a arquitetura da seção 5 como ponto de partida. Os repositórios shopcell-crm-ia e nexusgrowth-crm
   são exemplos: aproveite só o que serve ao meu negócio, não copie o que serve a outro.
5. Construa seguindo as seções 6 e 7 e me mostre a prova (comando + saída) antes de dizer que está pronto.
6. Segredos só em .env com permissão 600. Nunca imprima um segredo.
```

Dúvidas sobre o método: fale com o Rudnei.
