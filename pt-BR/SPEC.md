# Especificação do Registro Census

**Versão:** 0.1.0 (rascunho) · **Data:** 13/12/2026 · **Situação:** rascunho privado, ainda não publicado
**Editor:** Ok Computer Informática
**Versão em inglês (texto de referência):** [../en/SPEC.md](../en/SPEC.md)

> O projeto se chama Census, e o registro fica em `census.ia.br`. Se o domínio `personia.com.br` ficar disponível, o projeto pode mudar de nome depois.
>
> Em caso de diferença entre as duas versões, vale a versão em inglês.

---

## 0. Sobre este documento

### 0.1 Decisões e sugestões

Este rascunho mistura decisões já tomadas pelo dono do projeto com propostas do editor. Toda proposta está marcada como **[Sugestão]**. O que não está marcado é decisão. A seção 15 lista as duas coisas.

### 0.2 Convenções

As palavras DEVE, NÃO DEVE, DEVERIA, NÃO DEVERIA e PODE correspondem a MUST, MUST NOT, SHOULD, SHOULD NOT e MAY da RFC 2119 e da RFC 8174.

Os exemplos em JSON são ilustrativos. Quando um hash ou uma assinatura é calculado sobre um JSON, ele é antes canonizado com o JSON Canonicalization Scheme (JCS, RFC 8785). **[Sugestão]**

---

## 1. Objetivo e escopo

Personas de IA já falam em nome de empresas e de pessoas todos os dias: no WhatsApp, em sites, por telefone e nas redes sociais. Hoje ninguém consegue conferir, de forma pública e simples, se uma persona é mesmo da empresa que diz ser, qual modelo de IA roda por trás dela, o que ela pode fazer e se ainda está ativa.

O Registro Census é um cadastro público de personas de IA. Como a IA não tem personalidade jurídica, **todo registro é de uma persona ligada a um dono responsável**, pessoa física ou jurídica. O registro responde quatro perguntas para qualquer pessoa:

1. Esta persona é verdadeira, e quem responde por ela?
2. Este número, este site ou este perfil são canais oficiais desta persona?
3. Esta mensagem veio mesmo desta persona?
4. A persona está ativa, suspensa ou revogada?

Fora do escopo: o Registro **não** certifica o comportamento, a precisão ou a segurança da IA. Ele atesta quem é o dono, quais canais são oficiais e a situação do registro (ver 13.4).

---

## 2. Modelo: padrão aberto, validação central

O projeto segue o modelo do `registro.br` e das autoridades certificadoras da ICP-Brasil, e não o de uma wiki aberta:

- **Padrão aberto.** Esta especificação, os formatos de dados e os procedimentos de verificação são públicos. Qualquer um pode fazer um cliente, um verificador ou um espelho.
- **Validação central.** Só o **Operador do Registro** cria registros, valida donos e muda a situação. Na primeira versão, o Operador do Registro é a Ok Computer Informática.
- **Prova pública.** Cada registro é ancorado numa blockchain pública, compatível com o ERC-8004, para que qualquer pessoa confira que um registro existia numa data e não foi alterado.
- **Sem carteira cripto para o cliente.** O Operador do Registro grava na blockchain em nome do dono. Quem quiser pode pedir a transferência do token para a própria carteira (8.6).
- **Dados pessoais ficam fora da cadeia** por causa da LGPD. Só hashes e dados não pessoais vão para a blockchain.

**[Sugestão]** Uma versão futura pode credenciar terceiros como **Agentes de Registro**, parecidos com as Autoridades de Registro (ARs) da ICP-Brasil. Eles colheriam documentos e fariam a conferência de identidade dos donos, e o Operador do Registro manteria a palavra final sobre os registros.

---

## 3. Termos

| Termo | Significado |
| --- | --- |
| Persona | Uma identidade de IA com nome que conversa com pessoas: nome, imagem, voz, personalidade e canais. |
| Dono | A pessoa física (CPF) ou jurídica (CNPJ) legalmente responsável pela persona. |
| Operador do Registro | A entidade que mantém o registro e valida os donos. |
| Registro | O cadastro de uma persona. |
| Número de registro | O identificador permanente de um registro (seção 4). |
| Canal | Onde a persona fala com as pessoas: domínio, email, telefone ou WhatsApp, perfil em rede social, aplicativo. |
| Motor | O modelo ou a plataforma de IA por trás da persona (por exemplo Claude, GPT, Gemini, um modelo próprio). |
| Chave da persona | Um par de chaves que pertence à persona e serve para assinar mensagens (seção 7). |
| Verificador | Quem confere uma persona: um consumidor, uma plataforma, um banco, um aplicativo. |
| Nível | O grau de confiança de um registro (seção 5). |
| Reivindicação | O ato pelo qual o dono legítimo assume um registro pré-cadastrado (seção 11). |

---

## 4. Número de registro

### 4.1 Formato

```
PER-{país}-{ano}-{sequência}
PER-BR-2026-000001
```

| Parte | Regra |
| --- | --- |
| `PER` | Prefixo fixo. |
| `{país}` | Código ISO 3166-1 alfa-2 da jurisdição do dono no momento do registro. |
| `{ano}` | Ano em que o registro foi criado. |
| `{sequência}` | Seis dígitos ou mais, com zeros à esquerda, nunca reaproveitados. |

**[Sugestão]** PODE ser acrescentado um dígito verificador de dois algarismos (ISO 7064 MOD 97-10, o mesmo do IBAN) para pegar erros de digitação quando alguém digita o número a partir de um cartão impresso: `PER-BR-2026-000001-23`. O dígito é calculado sobre os caracteres depois de `PER-`, sem os hífens, com as letras convertidas em números (A=10 … Z=35). Os sistemas DEVEM aceitar o número com ou sem o dígito.

### 4.2 Regras

- O número de registro é **permanente**. Ele não muda quando mudam o dono, o motor, o nome ou os canais.
- Um número revogado ou encerrado **nunca é reaproveitado**.
- O país e o ano descrevem a criação do registro. Não mudam se o dono mudar de país depois.
- **[Sugestão]** A persona Cláudio, da Ok Computer, é registrada como `PER-BR-2026-000001`, como registro piloto.

---

## 5. Níveis de confiança

### 5.1 Níveis

| Nível | Código | Quem | O que é conferido | Selo público | Preço |
| --- | --- | --- | --- | --- | --- |
| Pré-cadastrada | `unclaimed` | Criado pelo Operador do Registro para uma persona que já existe publicamente (seção 11) | Só fontes públicas, citadas no registro | "Pré-cadastrada, não reivindicada pelo dono" | Gratuito |
| Autodeclarada | `self_declared` | Qualquer dono | Email do dono (e telefone **[Sugestão]**) confirmado por código | "Não verificada" | Não é vendido na v1: é o estado de um registro cuja anuidade venceu (10.3) |
| Verificada | `verified` | Dono identificado por contrato assinado (gov.br ou ICP-Brasil) | Seção 6, mais pelo menos um canal comprovado (seção 6.4) | "Verificada" | Anuidade |

Na v1 há um único plano pago: a Verificada, com anuidade de R$ 9,99 por persona, paga pelo Mercado Pago. **[Sugestão]** Um plano para empresas, com várias personas por conta, API e usuários da equipe, pode vir depois. Ele não seria um nível de confiança mais alto.

### 5.2 Atestações adicionais **[Sugestão]**

Atestações são marcas independentes que podem aparecer num registro de qualquer nível:

| Atestação | Significado |
| --- | --- |
| `channel:{id}:proven` | O controle de um canal específico foi comprovado (6.4). Aparece em cada canal. |
| `trademark_checked` | O Operador do Registro consultou o INPI e não achou marca registrada de terceiro igual ao nome da persona nas classes relevantes. |
| `cnpj_active` | Na última conferência, o CNPJ do dono estava com situação cadastral ATIVA na Receita Federal. A data aparece. |

### 5.3 Regras

- Um registro autodeclarado ou pré-cadastrado DEVE sempre mostrar o seu selo no mesmo lugar e com o mesmo destaque visual do selo "Verificada", para não ser confundido com um verificado.
- Um registro Verificado cuja renovação anual não é feita volta a `self_declared` depois do prazo de carência (10.3). Ele não desaparece.

---

## 6. Validação do dono

### 6.1 Contrato de adesão

Para criar ou reivindicar uma persona, pessoa física ou empresa, o requerente DEVE assinar digitalmente o **contrato de adesão** do Census. A assinatura do contrato é a prova de identidade do dono. Não há login por certificado: a área do dono usa email e senha, com 2 etapas opcionais.

1. O requerente preenche o pedido (nome, email, CPF ou CNPJ, empresa e persona) e o Registro gera o contrato em PDF, com número próprio (`CT-AAAA-NNNNNN`), os dados do pedido e a versão do texto.
2. O requerente baixa o PDF e o assina, sem editar o texto, com uma destas formas:

| Forma de assinatura | Quem pode usar | Conferência |
| --- | --- | --- |
| Assinatura eletrônica avançada do **gov.br** (conta prata ou ouro, em assinador.iti.br) | Pessoa física com CPF; o sócio ou administrador assina pela empresa | O Registro confere a integridade e o CPF; a cadeia gov.br é conferida pelo Operador (validar.iti.gov.br) até a raiz ficar cadastrada no sistema |
| Certificado **ICP-Brasil** e-CPF ou e-CNPJ (A1 ou A3), em PAdES | Pessoa física ou jurídica | Automática: cadeia até uma raiz ICP-Brasil vigente |
| Estrangeiros | Precisam de um certificado ICP-Brasil na v1. **[Sugestão]** A v2 pode aceitar certificados qualificados do eIDAS. | |

3. O requerente envia o PDF assinado. O Registro guarda o original e o assinado como **evidência de validação** (privada, ver 9.2).

### 6.2 O que o Registro confere

1. O PDF tem uma assinatura PAdES válida, e o arquivo original gerado pelo Registro está intacto dentro do assinado (assinatura incremental) e coberto pela assinatura.
2. A cadeia do certificado termina numa raiz vigente: ICP-Brasil (conferência automática) ou gov.br (conferida pelo Operador).
3. O certificado era válido no momento da assinatura. **[Sugestão]** Conferir também LCR ou OCSP e guardar a resposta.
4. O CPF ou CNPJ de quem assinou, lido do certificado (`otherName` do DOC-ICP-04: OIDs `2.16.76.1.3.1` CPF, `2.16.76.1.3.3` CNPJ e `2.16.76.1.3.4` CPF do responsável), corresponde ao dono declarado. Para empresa assinada por CPF, o CPF consta no QSA do CNPJ como sócio ou administrador, ou o requerente envia procuração.
5. Para dono com CNPJ: a situação cadastral na Receita Federal é ATIVA.

O pedido fica com uma destas situações: `aguardando` (contrato gerado), `conferida` (ICP-Brasil conferida automaticamente) ou `conferir` (assinado, falta a conferência do Operador). A decisão final é sempre do Operador do Registro (seção 2).

### 6.3 Declaração técnica da persona

**[Sugestão]** Depois da aprovação, o Registro gera a declaração de registro em JSON canonizado (JCS, RFC 8785), com o número, a parte pública, o identificador do dono, as chaves públicas da persona e a data. Ela é guardada junto com o contrato assinado e ancorada conforme a seção 8.

### 6.4 Comprovação de canais

Um registro Verificado DEVE ter pelo menos um canal comprovado. Cada canal é comprovado separadamente, e o resultado aparece no perfil público ao lado do canal.

| Canal | Forma de comprovação |
| --- | --- |
| Domínio | Registro DNS TXT `_census.{domínio}` com o valor `census-verify={número};token={token}`, **ou** o arquivo `https://{domínio}/.well-known/agent-registration.json` com uma entrada em `registrations` que corresponda à identidade ERC-8004 da persona (8.3). O segundo método usa o mesmo arquivo do ERC-8004, então um arquivo serve para os dois. |
| Email | Link ou código de uso único enviado ao endereço. **[Sugestão]** Para um endereço num domínio já comprovado, a prova do domínio basta. |
| Telefone ou WhatsApp | Código de uso único enviado ao número, **ou** uma mensagem com um token enviada do número para o número oficial do Registro. |
| Perfil em rede social | Um token colocado na bio do perfil ou num post público, conferido pelo Registro. |
| Aplicativo ou outro | **[Sugestão]** Um link da página oficial do aplicativo na loja para o perfil público da persona. |

Cada comprovação guarda o método, a data e a data da próxima reconferência. **[Sugestão]** O Registro reconfere cada canal comprovado pelo menos a cada 90 dias e na renovação. Um canal que falha em duas reconferências seguidas passa a aparecer como "não comprovado" no perfil público, e o dono é avisado.

---

## 7. Chaves da persona e mensagens assinadas

### 7.1 Chaves

- Todo registro DEVE ter pelo menos uma **chave da persona**. **[Sugestão]** Algoritmo: Ed25519 (EdDSA).
- A chave pública é publicada no registro como JWK (RFC 7517), com um identificador `kid` no formato `{número}#k{n}` (por exemplo `PER-BR-2026-000001#k1`).
- A chave privada pertence ao dono e fica nos sistemas dele (o robô, a plataforma que roda a persona). O Registro NÃO DEVE guardá-la. **[Sugestão]** Para donos sem estrutura técnica, o Registro PODE oferecer um serviço de assinatura hospedado, identificado como tal.
- As chaves têm situação própria: `active` (ativa), `retired` (aposentada: não assina mais, assinaturas antigas continuam válidas), `compromised` (comprometida: assinaturas feitas depois de `compromisedAt` são inválidas).
- Troca de chave: o dono acrescenta uma chave nova e aposenta a antiga. As duas ações ficam no histórico.

### 7.2 Mensagens assinadas **[Sugestão]**

A persona assina uma mensagem como um JWS (RFC 7515) em formato compacto:

- Cabeçalho protegido: `{"alg":"EdDSA","kid":"PER-BR-2026-000001#k1","typ":"census-msg+jwt"}`
- Conteúdo: `{"iss":"PER-BR-2026-000001","iat":<horário unix>,"txt":"<texto da mensagem>","ch":"<id do canal, opcional>"}`

Como um JWS compacto é longo, mensagens de chat DEVERIAM levar um link curto de verificação: a persona guarda o JWS no Registro e acrescenta `census.ia.br/m/{código}` à mensagem. Ao abrir o link, a pessoa vê o texto, a persona, a hora e o resultado da assinatura, e compara o texto com o que recebeu.

### 7.3 Como verificar uma mensagem

O verificador:

1. Lê o `kid` e busca o registro.
2. Confere a situação do registro (ativo, ou a mensagem é anterior à suspensão ou revogação).
3. Confere a situação da chave na data da mensagem.
4. Verifica a assinatura.
5. Mostra o resultado: válida, inválida, ou válida mas com a persona hoje suspensa ou revogada.

---

## 8. Ancoragem em blockchain e ERC-8004

### 8.1 O que vai para a cadeia

| Na cadeia | Fora da cadeia (banco do Registro) |
| --- | --- |
| Número de registro | Dados de contato do dono (email, telefone, endereço) |
| Data de criação do registro | CPF de dono pessoa física |
| Chaves públicas da persona | Evidências de validação (assinaturas, certificados, documentos) |
| Situação e nível | Dados de cobrança |
| Hash com sal do retrato público do registro | Conteúdo completo do registro, que pode ser corrigido e apagado |
| Token de identidade ERC-8004 e o seu URI | Nome de dono pessoa física |

Nada na cadeia pode conter nome, CPF, email, telefone ou endereço de pessoa física.

### 8.2 Hash do registro com sal **[Sugestão]**

```
recordHash = SHA-256( sal || JCS(retrato público do registro) )
```

- O `sal` são 32 bytes aleatórios, um por registro, guardados só fora da cadeia.
- Se um dono pessoa física pedir a exclusão (LGPD, art. 18), o Registro apaga os dados fora da cadeia e o sal. O hash na cadeia deixa de poder ser ligado a alguém.
- Quem tiver o retrato público e o sal (mostrado no perfil público enquanto o registro existir) pode recalcular o hash e comparar com a cadeia.

### 8.3 Compatibilidade com o ERC-8004

Cada registro Verificado é registrado como agente num Identity Registry do ERC-8004. **[Sugestão]** Registros pré-cadastrados e autodeclarados só entram no lote diário (8.4), para manter o custo baixo.

- O Operador do Registro chama `register(agentURI, metadata)` e guarda o token numa carteira de custódia.
- `agentURI` = `https://census.ia.br/p/{número}/agent-registration.json`. Esse arquivo fica fora da cadeia, então pode ser corrigido ou removido conforme a LGPD.
- Metadados gravados na cadeia **[Sugestão]**:

| `metadataKey` | `metadataValue` |
| --- | --- |
| `census.number` | Número de registro (UTF-8) |
| `census.recordHash` | Hash com sal de 32 bytes |
| `census.status` | Código da situação (UTF-8) |
| `census.level` | Código do nível (UTF-8) |

- O arquivo de registro do agente segue o formato do ERC-8004 (`type` `https://eips.ethereum.org/EIPS/eip-8004#registration-v1`, `name`, `description`, `image`, `services`, `active`, `registrations`, `supportedTrust`) e acrescenta um bloco de extensão `census` com o registro público. Ver `examples/agent-registration.json`.
- `services` lista os canais comprovados da persona: `web` para o site e o perfil público, `email`, e os endereços `A2A` ou `MCP` quando a persona os tiver.
- **Validation Registry.** Depois de validar o dono, o Operador do Registro grava um `validationResponse` com `response = 100` e `tag = "census-icp-brasil"`. Na suspensão, grava `response = 0` com a tag `census-suspended`. Outros clientes do ERC-8004 conseguem ler isso sem conhecer o Census.
- O identificador de agente do ERC-8004 fica no registro no formato `{namespace}:{chainId}:{identityRegistry}` mais o `agentId`, como define o ERC-8004.

### 8.4 Ancoragem em lote **[Sugestão]**

Uma vez por dia, o Registro monta uma árvore de Merkle com o `recordHash` de todos os registros alterados naquele dia e grava a raiz na cadeia. Cada registro guarda a sua prova de Merkle. Isso cobre todos os níveis, inclusive pré-cadastrados e autodeclarados.

### 8.5 Rede **[Sugestão]**

Base (camada 2 do Ethereum, com taxas baixas). No estudo acadêmico de 2026 sobre o ERC-8004 (arXiv 2606.26028), a Base teve a maior proporção de arquivos de registro válidos. O Registro DEVE poder mudar de rede: o identificador permanente é o número de registro, não o token.

### 8.6 Transferência para a carteira do dono

O dono de um registro Verificado PODE pedir que o token seja transferido para uma carteira que ele controle. Depois disso, o dono paga as taxas de rede das próprias atualizações, e o Registro continua gravando a sua validação pelo Validation Registry. Pelo ERC-8004, o `agentWallet` é apagado na transferência e precisa ser definido de novo pelo novo detentor.

---

## 9. Modelo de dados

### 9.1 Classes de visibilidade

Cada campo tem uma classe de visibilidade:

| Classe | Quem vê |
| --- | --- |
| `public` | Qualquer pessoa, no perfil público, nas consultas e na API. |
| `owner` | Só o dono (e os usuários da equipe autorizados por ele), na área do dono. |
| `registry` | Só o Operador do Registro. Nunca aparece publicamente. |

### 9.2 Campos

O perfil público é pensado como um registro civil de pessoa: foto, nome, data de "nascimento" (início da atividade), o responsável e o registro de cada mudança.

**Identidade**

| Campo | Tipo | Visibilidade | Observações |
| --- | --- | --- | --- |
| `number` | texto | pública | Seção 4. |
| `name` | texto | pública | Nome de exibição, por exemplo "Lu". |
| `aliases` | lista de textos | pública | Nomes anteriores ou alternativos. |
| `photo` | URL de imagem | pública | Imagem principal da persona (avatar, ilustração, rosto gerado). O dono declara que tem os direitos sobre a imagem e que ela não reproduz uma pessoa real sem autorização. |
| `gallery` | lista de URLs | pública | **[Sugestão]** Outras imagens oficiais, até 5. |
| `voiceSample` | URL de áudio | pública | **[Sugestão]** Amostra opcional da voz oficial, para as pessoas reconhecerem a voz verdadeira. |
| `description` | texto | pública | Apresentação curta, até 500 caracteres. |
| `purpose` | texto | pública | Para que serve a persona (atendimento, vendas, assistente interno…). |
| `languages` | lista | pública | Códigos BCP 47. |
| `kind` | enumeração | pública | `ai_assistant` (responde sozinha com IA), `human_operated` (personagem operado por pessoas), `hybrid` (híbrido). |
| `activeSince` | data | pública | Quando a persona começou a falar com o público, segundo o dono. |
| `registeredAt` | data | pública | Criação do registro. |
| `validUntil` | data | pública | Fim do período anual vigente (Verificada). |

**Dono**

| Campo | Tipo | Visibilidade | Observações |
| --- | --- | --- | --- |
| `owner.type` | `pj` ou `pf` | pública | |
| `owner.legalName` | texto | pública (PJ) | Razão social como na Receita Federal. |
| `owner.tradeName` | texto | pública (PJ) | Nome fantasia. |
| `owner.cnpj` | texto | pública (PJ) | O CNPJ é dado público no Brasil. |
| `owner.displayName` | texto | pública só se o dono quiser (PF) | A pessoa física escolhe mostrar o nome ou aparecer como "Pessoa física, verificada". |
| `owner.cpf` | texto | registro | Nunca aparece no perfil público, nem mascarado. |
| `owner.contactEmail` | texto | dono | |
| `owner.contactPhone` | texto | dono | |
| `owner.address` | objeto | dono | |
| `owner.users` | lista | dono | Pessoas da equipe com acesso à área do dono (**[Sugestão]** futuro plano para empresas). |

**Motor**

| Campo | Tipo | Visibilidade | Observações |
| --- | --- | --- | --- |
| `engine.provider` | texto | pública | Por exemplo Anthropic, OpenAI, Google, próprio. |
| `engine.model` | texto | pública | Nome do modelo, como declarado pelo dono. |
| `engine.since` | data | pública | |
| `engine.history` | lista | pública | Motores anteriores, com datas. |
| `engine.platform` | texto | pública | **[Sugestão]** Opcional: a plataforma de robô ou o integrador que roda a persona. |

O motor é declarado pelo dono. O Registro não confere tecnicamente; o perfil mostra "declarado pelo dono".

**Canais**

| Campo | Tipo | Visibilidade | Observações |
| --- | --- | --- | --- |
| `channels[].type` | enumeração | pública | `domain`, `web`, `email`, `phone`, `whatsapp`, `instagram`, `tiktok`, `x`, `linkedin`, `youtube`, `app`, `a2a`, `mcp`, `other`. |
| `channels[].value` | texto | pública | O endereço, número ou perfil. |
| `channels[].proof` | objeto | pública | Método, data, próxima reconferência, resultado. |
| `channels[].evidence` | objeto | registro | Tokens e resultados brutos das conferências. |

**Limites**

O que a persona pode e não pode fazer em nome do dono. É o que ajuda a pessoa a perceber um golpe: "a Lu verdadeira nunca pede chave Pix".

| Campo | Tipo | Visibilidade |
| --- | --- | --- |
| `limits.never[]` | lista de códigos | pública |
| `limits.may[]` | lista de códigos | pública |
| `limits.notes` | texto | pública |

**[Sugestão]** Códigos padronizados, para os aplicativos compararem automaticamente:

| Código | Significado |
| --- | --- |
| `REQUEST_PAYMENT` | Pede que a pessoa pague ou transfira dinheiro (inclusive Pix). |
| `REQUEST_CARD_DATA` | Pede número ou código de segurança do cartão. |
| `REQUEST_PASSWORD` | Pede senha ou código de acesso. |
| `REQUEST_DOCUMENTS` | Pede documentos de identidade. |
| `SIGN_CONTRACTS` | Fecha contratos em nome do dono. |
| `GIVE_MEDICAL_ADVICE` | Dá orientação médica. |
| `GIVE_LEGAL_ADVICE` | Dá orientação jurídica. |
| `GIVE_FINANCIAL_ADVICE` | Dá recomendação de investimento. |
| `PROCESS_PAYMENT` | Conclui um pagamento que a pessoa iniciou, dentro de um canal oficial. |
| `SCHEDULE` | Agenda atendimentos. |

**Chaves, situação e histórico**

| Campo | Tipo | Visibilidade |
| --- | --- | --- |
| `keys[]` | JWK + situação | pública (só a chave pública) |
| `status` | enumeração (seção 10) | pública |
| `statusReason` | texto | pública (curto, sem dado pessoal) |
| `discontinuedAt` | data | pública (só `discontinued`): quando a persona foi descontinuada |
| `memorial` | objeto `{pt, en}` | pública (só `discontinued`): resumo curto do que aconteceu, com base nas fontes |
| `summary` | objeto `{pt, en}` | pública (pré-cadastros): descrição curta da persona, com base nas fontes |
| `photoCredit` | objeto `{title, url}` | pública: origem da imagem, mostrada abaixo da foto |
| `level` | enumeração (seção 5) | pública |
| `attestations[]` | lista (5.2) | pública |
| `history[]` | eventos com data e tipo | pública |
| `abuseContact` | URL ou email | pública |
| `chain` | identificador ERC-8004, `agentId`, última transação de ancoragem, prova de Merkle | pública |
| `sources[]` | URLs | pública (só em registros pré-cadastrados) |
| `billing` | plano, faturas, forma de pagamento | dono |
| `validationEvidence` | declarações assinadas, certificados, consultas à Receita | registro (o dono pode baixar as suas) |
| `salt` | 32 bytes | pública enquanto o registro existir, apagado na exclusão |
| `internalNotes` | texto | registro |

Um exemplo completo está em `examples/persona-record.json`, e a parte privada em `examples/owner-area.json`.

---

## 10. Ciclo de vida

### 10.1 Situações

| Situação | Significado | Perfil público |
| --- | --- | --- |
| `unclaimed` | Pré-cadastrada pelo Registro a partir de fontes públicas (seção 11). | Visível, com aviso claro. |
| `pending` | Criada por um dono, conferências não terminadas. | Não visível. |
| `active` | Registro válido (qualquer nível, menos pré-cadastrada). | Visível. |
| `grace` | Período anual terminou, renovação não paga. | Visível, com alerta. |
| `suspended` | Inválido temporariamente. | Visível, em vermelho, com o motivo. |
| `revoked` | Inválido de forma permanente por decisão do Registro. | Visível, em vermelho, com o motivo. O número nunca é reaproveitado. |
| `closed` | Encerrado a pedido do dono. | Visível como encerrado, com histórico. |
| `discontinued` | **In memoriam**: a persona foi descontinuada pela empresa que a criou. Pode ser criado pelo Registro a partir de fontes públicas (seção 11), mesmo para personas que deixaram de existir antes do Census. | Visível como memória: selo "In memoriam", período de atividade, o que aconteceu e as fontes. A foto aparece em tons de cinza. O número nunca é reaproveitado. |

```mermaid
stateDiagram-v2
    [*] --> unclaimed: Registro pré-cadastra
    [*] --> pending: Dono cria
    unclaimed --> active: Dono reivindica (seção 11)
    unclaimed --> closed: Dono pede remoção
    pending --> active: Conferências aprovadas
    active --> grace: Fim do período anual
    grace --> active: Renovação paga e conferida
    grace --> active: Volta a autodeclarada
    active --> suspended: Seção 10.4
    suspended --> active: Causa resolvida
    suspended --> revoked: Causa não resolvida
    active --> closed: Dono encerra
    [*] --> discontinued: Registro cria a memória (seção 11)
    active --> discontinued: Dono ou Registro informa o fim
    unclaimed --> discontinued: Fontes mostram o fim
    discontinued --> [*]
    revoked --> [*]
    closed --> [*]
```

### 10.2 Renovação

Registros Verificados são renovados todo ano. Na renovação, o Registro DEVE:

1. Pedir ao dono que assine uma nova declaração de registro com um certificado ICP-Brasil válido (certificados vencem, em geral a cada um a três anos).
2. Conferir de novo a situação do CNPJ do dono.
3. Reconferir todos os canais comprovados.

É essa conferência anual que pegaria um caso como o da Oi, cujo CNPJ aparece na Receita Federal como "OI S.A. - FALIDA" enquanto a persona Joice pode continuar em uso.

### 10.3 Prazo de carência **[Sugestão]**

30 dias depois de `validUntil`. Durante a carência, o selo diz "Verificada, renovação pendente". Depois da carência, o registro volta a `self_declared` e mantém o número e o histórico.

### 10.4 Suspensão e revogação

| Causa | Ação |
| --- | --- |
| Dono informa chave da persona comprometida | Chave marcada como `compromised`; o registro continua ativo com uma chave nova. |
| Dono pede uma pausa | `suspended` até o dono pedir a volta. |
| CNPJ do dono fica BAIXADO, INAPTO, ou o nome passa a mostrar FALIDA | `suspended`; o dono e, quando conhecido, o administrador judicial são avisados. **[Sugestão]** `revoked` depois de 90 dias se não houver transferência (10.5). |
| Fraude nas evidências de validação | `revoked`. |
| Ordem judicial | Conforme a ordem. |
| Uso indevido comprovado (a persona copia outra persona ou marca) | `suspended`, depois o processo de disputa (10.6). |

Toda mudança de situação vira um evento público no histórico, com a data e um motivo curto, sem dado pessoal.

### 10.5 Transferência de dono

O número de registro continua o mesmo. O histórico mostra a transferência.

1. **Transferência combinada:** o dono atual e o novo dono assinam a declaração de transferência com certificados ICP-Brasil. O novo dono passa pela seção 6.
2. **Sucessão empresarial** (fusão, incorporação, venda do negócio): a sucessora assina com o seu e-CNPJ e apresenta o documento societário que mostra a sucessão. O Registro decide.
3. **Falência ou encerramento:** o administrador judicial ou quem o juiz indicar pode pedir a transferência, com o documento judicial.

### 10.6 Disputa de nome **[Sugestão]**

Um processo inspirado no que o registro.br usa para conflitos de domínio: um terceiro com marca registrada ou uso público anterior pode abrir uma disputa; o registro passa a mostrar "em disputa"; as duas partes apresentam provas; o Registro decide, ou segue uma decisão judicial ou arbitral.

---

## 11. Pré-cadastro das personas que já existem

### 11.1 Objetivo

Muitas personas de marca já existem (Lu, Bia, Aura e outras). O Registro pré-cadastra essas personas com informação pública, para que:

- as pessoas já possam procurá-las e ver quem está por trás segundo fontes públicas;
- a empresa dona possa assumir o registro com o seu certificado digital, sem começar do zero.

### 11.2 Registros pré-cadastrados

- Situação `unclaimed`, nível `unclaimed`.
- Criados só pelo Operador do Registro.
- **[Sugestão]** Contêm só informação publicada pelo dono ou pela imprensa, cada item com a sua fonte em `sources[]`.
- **[Sugestão]** Sem logo da marca e sem foto oficial da persona até o dono reivindicar o registro. O perfil mostra uma imagem neutra.
- **[Sugestão]** Um aviso claro no topo do perfil: "Este registro foi criado pelo Census a partir de fontes públicas. [Empresa] não reivindicou nem endossou este registro."
- Sem chaves da persona, sem canais comprovados, sem token ERC-8004 na cadeia. Só o hash no lote diário (8.4).
- O dono identificado pelas fontes públicas aparece como "Provável dono (fontes públicas)". Quando as fontes não ligam a persona a um CNPJ, o campo diz "Dono não identificado".
- **[Sugestão]** Um botão visível "Sou o dono" e um botão "Pedir remoção" em todo registro pré-cadastrado.

### 11.3 Reivindicação

1. A empresa começa a reivindicação pela página do registro ou pela área do dono.
2. Assina a declaração de registro com o e-CNPJ do CNPJ que aparece como provável dono (seção 6).
3. Se o CNPJ do certificado for diferente do provável dono (por exemplo, outra empresa do mesmo grupo opera a persona), a empresa **[Sugestão]** comprova o controle de pelo menos um canal oficial da persona (6.4) e o Registro decide.
4. Quando nenhum dono foi identificado, a reivindicação exige a assinatura com e-CNPJ mais a comprovação de pelo menos um canal oficial.
5. Com sucesso, o registro passa a `active`, no nível `verified` (depois do pagamento) ou `self_declared`, mantém o número de registro, e o histórico mostra "Reivindicado pelo dono em [data]". A partir daí o dono pode subir a foto e o logo oficiais, acrescentar canais e chaves e corrigir os dados.

### 11.4 Remoção **[Sugestão]**

O provável dono pode pedir a remoção de um registro pré-cadastrado, assinando o pedido com o seu e-CNPJ ou escrevendo de um canal oficial. O registro passa a `closed` com o motivo "Removido a pedido do provável dono". O número não é reaproveitado.

### 11.5 Lista inicial

A primeira lista de pré-cadastro são as 22 personas mapeadas no documento de concepção (12 brasileiras e 10 estrangeiras): `examples/preregistration-seed.json`. As estrangeiras são pré-cadastradas, mas não podem ser reivindicadas na v1 (6.1).

---

## 12. Consulta pública

### 12.1 Busca

A página de consulta funciona como a do registro.br: uma caixa de busca, com o tipo detectado sozinho ou escolhido por abas.

| Buscar por | Exemplo |
| --- | --- |
| Número de registro | `PER-BR-2026-000001` |
| Nome da persona | `Lu` |
| Número de telefone ou WhatsApp | `+55 11 99999-0000` |
| Domínio ou site | `magazineluiza.com.br` |
| Perfil em rede social | `@magalu` |
| CNPJ do dono | `47.960.950/0001-21` |

Uma busca por um canal que não pertence a nenhum registro DEVE dizer isso com clareza: "Nenhuma persona registrada usa este número. Cuidado se alguém disser que este é um canal oficial."

### 12.2 Perfil público

`https://census.ia.br/p/{número}` mostra os campos públicos da seção 9. As telas estão em [TELAS.md](TELAS.md).

### 12.3 QR code

Cada registro tem um QR code com o endereço do perfil público. O dono coloca no site, no perfil do WhatsApp e no material impresso.

O QR code sozinho não prova nada: um golpista pode copiá-lo. As pessoas DEVEM ser orientadas a conferir se a página aberta está em `census.ia.br` e se o canal que estão usando aparece no perfil como comprovado.

### 12.4 Carteira da persona

A persona registrada (nível *verificada* ou *não verificada*) e ativa ganha uma **carteira da persona**: um documento de identidade da IA, em PDF do tamanho de um cartão (85,6 × 54 mm), com frente e verso. Pré-cadastros não têm carteira.

| Lado | Conteúdo |
| --- | --- |
| Frente | Foto, nome, número de registro, responsável (com CNPJ, quando houver), tipo, nível de confiança, situação, data de emissão, validade e código da carteira. |
| Verso | QR code de conferência, instruções para conferir, código da carteira e o aviso de que a carteira identifica uma IA, não uma pessoa. |

Os rótulos vêm em português e inglês no mesmo cartão. O visual é o do Census e NÃO DEVE imitar documentos oficiais (CNH, RG, gov.br).

**Emissão.** O dono baixa a carteira na área do dono e o Census pode emiti-la no painel de administração. Cada emissão gera um código novo no formato `CI-XXXX-XXXX` e substitui a carteira anterior da mesma persona. A validade é a do registro; sem data de validade, é de um ano a partir da emissão.

**Assinatura.** O PDF é assinado digitalmente pelo Census (PAdES, `ETSI.CAdES.detached`, RSA 3072 com SHA-256), com um certificado próprio do Census, que não é ICP-Brasil. O certificado público fica em `https://census.ia.br/.well-known/census-carteira.pem`. Qualquer alteração no arquivo quebra a assinatura. Os leitores de PDF mostram a identidade de quem assinou como desconhecida, porque o certificado não vem de uma autoridade reconhecida por eles.

**Conferência.** O QR code abre `https://census.ia.br/p/<número>?carteira=<código>`. A página mostra o perfil e, acima dele, a situação da carteira agora:

| Situação | Significado |
| --- | --- |
| `valida` | É a carteira atual da persona, dentro da validade, e a persona está ativa. |
| `substituida` | Saiu uma carteira mais nova para a mesma persona. |
| `vencida` | A validade da carteira passou. |
| `revogada` | O Census cancelou a carteira. |
| `persona_inativa` | A carteira foi emitida, mas a persona está suspensa, revogada ou encerrada. |
| `inexistente` | Não há carteira com esse código. |

Se o código for de outra persona, a página avisa que a carteira pode ser falsa. A mesma consulta existe na API: `GET /api/publico/carteira/<código>`. Como no QR code do perfil (12.3), a pessoa DEVE conferir que a página aberta está em `census.ia.br`.

### 12.5 Consulta em texto (estilo WHOIS) **[Sugestão]**

`https://census.ia.br/whois/{consulta}` devolve texto puro, para quem está acostumado com `whois`:

```
% Registro Census
% Termos de uso: https://census.ia.br/termos

number:       PER-BR-2026-000001
name:         Cláudio
kind:         ai_assistant
status:       active
level:        verified
owner:        OK COMPUTER INFORMATICA LTDA
owner-cnpj:   00.000.000/0001-00
engine:       Anthropic / Claude (declarado pelo dono)
channel:      domain okcomputer.com.br (proven, dns, 2026-12-13)
channel:      whatsapp +55 51 0000-0000 (proven, code, 2026-12-13)
key:          PER-BR-2026-000001#k1 Ed25519 active
registered:   2026-12-13
valid-until:  2027-12-13
chain:        eip155:8453:0x… agentId 1
```

(Os valores acima são fictícios.)

### 12.6 API

**[Sugestão]** API REST com respostas em JSON. A leitura pública é gratuita, com limite de uso. Limites maiores e operações de escrita fariam parte do futuro plano para empresas.

| Método e caminho | O que faz |
| --- | --- |
| `GET /api/v1/personas/{número}` | Registro público. |
| `GET /api/v1/lookup?channel={tipo}:{valor}` | Registros que listam este canal, com a situação da comprovação. |
| `GET /api/v1/search?q={texto}` | Busca por nome, número ou dono. |
| `POST /api/v1/verify` | Corpo: um JWS. Devolve o resultado da verificação (7.3). |
| `GET /p/{número}/agent-registration.json` | Arquivo de registro do ERC-8004. |
| `GET /api/v1/personas/{número}/history` | Eventos do histórico. |

---

## 13. Privacidade e LGPD

### 13.1 Princípios

- **Minimização:** só se coletam os dados necessários para identificar o dono e verificar a persona.
- **Separação:** dados pessoais fora da cadeia, só hashes com sal na cadeia (seção 8).
- **Escolha do dono:** o dono pessoa física escolhe se mostra o próprio nome.
- **Exclusão:** o dono pessoa física pode encerrar o registro e pedir a exclusão dos seus dados pessoais, respeitados os prazos legais de guarda. O sal é apagado, e o hash na cadeia não aponta para ninguém. O número de registro e um histórico mínimo de "encerrado" permanecem, sem dado pessoal. **[Sugestão]**

### 13.2 Papéis e bases legais **[Sugestão, a validar com advogado de LGPD]**

| Tratamento | Base legal (LGPD, art. 7º) |
| --- | --- |
| Identificação e validação do dono | Execução de contrato (V) |
| Guarda das evidências de validação | Exercício regular de direitos e cumprimento de obrigação legal (VI, II) |
| Publicação de dados de pessoa jurídica | Não é dado pessoal, ou legítimo interesse (IX) |
| Publicação do nome de pessoa física | Consentimento (I), que pode ser revogado |
| Pré-cadastro de personas de marca | Legítimo interesse (IX); só dados de pessoa jurídica e fontes públicas |

O Operador do Registro é o controlador dos dados que guarda. DEVE indicar um encarregado de dados e publicar um aviso de privacidade.

### 13.3 Imagem e voz

O dono declara que tem os direitos sobre a foto, as imagens e a amostra de voz da persona, e que elas não reproduzem a imagem ou a voz de uma pessoa real sem autorização dela. **[Sugestão]** O Registro remove, a pedido fundamentado, qualquer imagem ou voz que reproduza uma pessoa real sem autorização.

### 13.4 Responsabilidade

O Registro atesta a identidade do dono, os canais oficiais e a situação do registro nas datas mostradas. Não atesta o conteúdo, a precisão, a segurança ou a legalidade do que a persona diz ou faz. Os termos de uso DEVEM dizer isso com clareza. **[Sugestão]**

---

## 14. Segurança

- **Nomes parecidos:** o perfil sempre mostra dono, nível e canais comprovados ao lado do nome; os resultados de busca mostram o selo antes do nome.
- **QR codes e páginas de perfil falsos:** as pessoas aprendem a conferir o domínio `census.ia.br`. **[Sugestão]** Uma campanha pública curta: "Confira no census.ia.br".
- **Chave da persona comprometida:** o dono avisa na área do dono; a chave é marcada como comprometida com data; mensagens assinadas depois dessa data falham.
- **Invasão do Registro:** as âncoras na cadeia permitem que qualquer um perceba registros alterados. As chaves de assinatura do próprio Registro ficam num módulo de segurança em hardware (HSM). **[Sugestão]**
- **Abuso da consulta:** limites de uso; nenhuma consulta devolve dado privado; donos pessoa física podem ficar anônimos no perfil.
- **Certificados de dono revogados:** o Registro confere LCR ou OCSP na assinatura e guarda a resposta como evidência, para mostrar depois que o certificado era válido quando foi usado.

---

## 15. Decisões e sugestões

### 15.1 Decidido pelo dono do projeto

- Nome: Census, com o registro em `census.ia.br`. Se o `personia.com.br` ficar disponível, o projeto pode mudar de nome.
- Toda persona tem um dono responsável (pessoa física ou jurídica).
- Padrão aberto no GitHub, validação centralizada pelo Operador do Registro (modelo registro.br e autoridades certificadoras).
- Níveis: Verificada com dono identificado por contrato assinado (gov.br ou ICP-Brasil) e anuidade de R$ 9,99 (o nível gratuito saiu da v1); plano para empresas com API fica para depois.
- Compatível com o ERC-8004.
- Dados pessoais fora da blockchain por causa da LGPD; só hashes na cadeia.
- O cliente não precisa de carteira cripto.
- Pré-cadastro das personas que já existem, pronto para a empresa dona assumir o controle assinando o contrato de adesão.
- Especificação em inglês com versão em português; repositório privado até o lançamento.
- Site no estilo do registro.br, mais puxado para um registro de pessoas: perfil público com foto e dados públicos, área do dono com dados privados.

### 15.2 Sugestões deste rascunho

- Dígito verificador no número de registro; Cláudio como registro 000001.
- Atestações adicionais (marca conferida, CNPJ ativo).
- Assinatura CAdES-BES destacada com canonização JCS; aplicativo assinador local.
- Aceitar e-CPF de sócio do QSA para dono pessoa jurídica.
- Reconferência de canais a cada 90 dias; carência de 30 dias; 90 dias até a revogação depois de falência.
- Chaves Ed25519 para a persona; formato JWS para mensagens; links curtos de verificação.
- Construção do hash com sal; token ERC-8004 só para registros Verificados; lote diário com Merkle; rede Base; chaves de metadados; tags no Validation Registry.
- Códigos padronizados de limites.
- Processo de disputa de nome.
- Cuidados no pré-cadastro: só fontes públicas, sem logo nem foto oficial, aviso de que a empresa não endossou, pedido de remoção.
- Consulta em texto estilo WHOIS e caminhos da API REST.
- Tabela de bases legais (a validar com advogado).
- Agentes de Registro numa versão futura.

### 15.3 Em aberto

- Preço de cada nível.
- Rede e custódia da carteira do Registro.
- Se donos pessoa física precisam de e-CPF desde o início ou podem começar como autodeclarados.
- Busca da marca "Census" no INPI.
