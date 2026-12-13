# Census: telas principais (esboços)

**Versão:** 0.1.0 (rascunho) · **Data:** 13/12/2026
**Versão em inglês:** [../en/SCREENS.md](../en/SCREENS.md)

O site segue o estilo do registro.br: uma consulta pública limpa no centro, com a área do dono atrás de um login. É mais parecido com um registro de pessoas do que com um registro de domínios: cada persona tem uma página de perfil que lembra um registro civil, com foto, nome, data de "nascimento", responsável e o histórico completo de mudanças.

São esboços de disposição, não o design final. Os números de seção se referem à [SPEC.md](SPEC.md).

---

## 1. Página inicial e consulta

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [logo Census]                  Consultar   Registrar   Área do dono     │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│         Confira se uma persona de IA é verdadeira e quem está por trás   │
│                                                                          │
│   ( Nome )( Número )( Telefone/WhatsApp )( Site )( @perfil )( CNPJ )     │
│   ┌────────────────────────────────────────────────────┐ ┌───────────┐   │
│   │ ex.: Lu, PER-BR-2026-000001, +55 11 99999-0000      │ │ Consultar │  │
│   └────────────────────────────────────────────────────┘ └───────────┘   │
│                                                                          │
│     [Verificar uma mensagem]        [Ler um QR code]                     │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────┤
│  Como funciona: 1 Dono identificado por contrato assinado               │
│                 2 Canais oficiais comprovados                            │
│                 3 Prova pública em blockchain                            │
│  Personas registradas: 1.234 · Verificadas: 321                          │
└──────────────────────────────────────────────────────────────────────────┘
```

- O tipo de busca é detectado pelo que a pessoa digita; as abas só forçam um tipo.
- A página carrega rápido e funciona sem login.

### 1.1 Números e listas

Logo abaixo da busca, quatro cartões com os totais: **Personas registradas** e **Verificadas** em destaque (maiores, o de verificadas em verde), e **Pré-cadastradas** e **In memoriam** menores. Cada cartão leva à lista correspondente (`/lista?nivel=todas|verificadas|pre|memoriam`, em inglês `/en/list`), que mostra os registros em ordem de número, com abas para trocar de lista e o total de cada uma.

## 2. Resultado da busca

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Resultados para "Aura"                                3 encontradas     │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [VERIFICADA]  Aura                     PER-BR-2026-000014     │
│  │ foto │  TELEFONICA BRASIL S.A. · Assistente com IA · desde fev/2018   │
│  └──────┘  Canais: vivo.com.br ✓  WhatsApp ✓                             │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [PRÉ-CADASTRADA, NÃO REIVINDICADA]  Aura  PER-ES-2026-000031  │
│  │ ---- │  Provável dono: Telefónica S.A. (fontes públicas)              │
│  └──────┘                                                                │
├──────────────────────────────────────────────────────────────────────────┤
│  ┌──────┐  [NÃO VERIFICADA]  Aura Consultoria IA   PER-BR-2026-000877    │
│  │ foto │  Pessoa física · Assistente com IA                             │
│  └──────┘                                                                │
└──────────────────────────────────────────────────────────────────────────┘
```

- O selo de nível vem **antes** do nome, para um nome parecido ser fácil de notar (SPEC 14).
- Registros pré-cadastrados mostram uma imagem neutra no lugar da foto (SPEC 11.2).

## 3. Consulta de um canal sem registro

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ⚠  Nenhuma persona registrada usa o número +55 11 98888-7777            │
│                                                                          │
│  Se alguém disse que este é um canal oficial de uma empresa,             │
│  tenha cuidado. Não envie dinheiro, senhas nem documentos.               │
│                                                                          │
│  [Ver as personas da empresa]          [Denunciar este número]           │
└──────────────────────────────────────────────────────────────────────────┘
```

## 4. Perfil público da persona

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Census › Consulta › PER-BR-2026-000001       [Compartilhar] [QR]        │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Cláudio                         [VERIFICADA ✓]     │
│  │              │  │  PER-BR-2026-000001                                 │
│  │     FOTO     │  │  Assistente com IA · Português                      │
│  │              │  │                                                     │
│  └──────────────┘  │  Situação        Ativa                              │
│  [▶ Ouvir a voz]   │  Em atividade    desde jan/2026                     │
│                    │  Registrada em   13/12/2026                         │
│  ┌────────┐        │  Válida até      13/12/2027                         │
│  │  QR    │        │                                                     │
│  └────────┘        │  "Assistente de IA da Ok Computer Informática.      │
│                    │   Atende clientes sobre certificados digitais…"     │
├────────────────────┴─────────────────────────────────────────────────────┤
│  DONO RESPONSÁVEL                                                        │
│  OK COMPUTER INFORMATICA LTDA · CNPJ 00.000.000/0001-00                  │
│  Validado com e-CNPJ ICP-Brasil em 13/12/2026 · CNPJ ativo ✓             │
├──────────────────────────────────────────────────────────────────────────┤
│  CANAIS OFICIAIS                                                         │
│  ✓ okcomputer.com.br          comprovado por DNS em 13/12/2026           │
│  ✓ WhatsApp +55 51 0000-0000  comprovado por código em 13/12/2026        │
├──────────────────────────────────────────────────────────────────────────┤
│  O QUE ESTA PERSONA NUNCA FAZ                                            │
│  ✗ Pedir senha   ✗ Pedir dados de cartão   ✗ Assinar contratos           │
├──────────────────────────────────────────────────────────────────────────┤
│  MOTOR (declarado pelo dono)                                             │
│  Anthropic · Claude · desde jan/2026                                     │
├──────────────────────────────────────────────────────────────────────────┤
│  HISTÓRICO                                                               │
│  13/12/2026  Registrada                                                  │
│  13/12/2026  Dono validado (e-CNPJ)                                      │
│  13/12/2026  Canais comprovados: domínio, WhatsApp                       │
├──────────────────────────────────────────────────────────────────────────┤
│  PROVA PÚBLICA                                                           │
│  Chave PER-BR-2026-000001#k1 · Ed25519 · impressão digital 3F:A1:…       │
│  Blockchain: Base · agentId 1 · última âncora 13/12/2026  [Ver prova]    │
├──────────────────────────────────────────────────────────────────────────┤
│  [Verificar uma mensagem do Cláudio]       [Denunciar uso indevido]      │
└──────────────────────────────────────────────────────────────────────────┘
```

- Disposição inspirada num documento de identidade: foto à esquerda, os dados principais à direita, depois as seções numa ordem fixa.
- Para `suspended` e `revoked`, uma faixa vermelha toma o lugar da linha de situação, com o motivo.
- O botão "Denunciar uso indevido" leva ao `abuseContact`.

**Conferência da carteira.** Quando o perfil abre pelo QR code de uma carteira (`?carteira=<código>`), aparece acima dele um quadro com a situação da carteira: verde se vale, azul se foi substituída, venceu ou a persona não está ativa, vermelho se foi revogada, não existe ou é de outra persona (SPEC 12.4).

### 4.1 Perfil de um registro pré-cadastrado

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ⓘ Este registro foi criado pelo Census a partir de fontes públicas.     │
│    A Magazine Luiza S/A não reivindicou nem endossou este registro.      │
│    [Sou o dono]                              [Pedir remoção]             │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Lu             [PRÉ-CADASTRADA, NÃO REIVINDICADA]  │
│  │ (sem imagem) │  │  PER-BR-2026-000002                                 │
│  └──────────────┘  │  Provável dono (fontes públicas):                   │
│                    │  MAGAZINE LUIZA S/A · CNPJ 47.960.950/0001-21       │
├────────────────────┴─────────────────────────────────────────────────────┤
│  Nenhum canal oficial foi comprovado ainda.                              │
│  Fontes: [Bain] [Meio & Mensagem]                                        │
└──────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Perfil In memoriam (persona descontinuada)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Esta persona de IA foi descontinuada. O registro fica como memória,     │
│  montado com fontes públicas.                                            │
├────────────────────┬─────────────────────────────────────────────────────┤
│  ┌──────────────┐  │  Tay                                [IN MEMORIAM]   │
│  │ foto em tons │  │  PER-US-2026-000024                                 │
│  │   de cinza   │  │  Criada por: Microsoft Corporation                  │
│  └──────────────┘  │  Em atividade: mar/2016 a mar/2016                  │
├────────────────────┴─────────────────────────────────────────────────────┤
│  O que aconteceu: resumo curto, com base nas fontes.                     │
│  Fontes: [Wikipedia] [TechCrunch]                                        │
└──────────────────────────────────────────────────────────────────────────┘
```

Sem foto, o quadro mostra o ícone de usuário com "sem imagem", também em cinza.

## 5. Verificar uma mensagem

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Verificar uma mensagem                                                  │
│  Cole o link de verificação ou a mensagem assinada:                      │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │ https://census.ia.br/m/7KQ2…                                       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│  [Verificar]                                                             │
├──────────────────────────────────────────────────────────────────────────┤
│  ✓ Mensagem autêntica do Cláudio (PER-BR-2026-000001)                    │
│    Enviada em 13/12/2026 às 14:02 · chave k1 · persona ativa             │
│    Texto: "Seu certificado está pronto para retirada…"                   │
│    Compare este texto com o que você recebeu.                            │
└──────────────────────────────────────────────────────────────────────────┘
```

Resultados possíveis: autêntica; assinatura inválida; autêntica, mas a persona hoje está suspensa ou revogada; chave comprometida na data da assinatura.

## 6. Cadastro e reivindicação, passo a passo

```
 1 Conta ─── 2 Dono ─── 3 Persona ─── 4 Canais ─── 5 Contrato ─── 6 Plano
```

1. **Conta:** email e senha; email confirmado por código.
2. **Dono:** CNPJ (dados preenchidos a partir da Receita Federal) ou CPF; escolha se o nome da pessoa física aparece.
3. **Persona:** nome, foto, descrição, finalidade, tipo, idiomas, motor, limites. Declaração de direitos sobre a imagem.
4. **Canais:** acrescentar domínio, WhatsApp, email, perfis; cada um mostra como comprovar (registro DNS, código, token na bio).
5. **Contrato:** baixar o contrato de adesão em PDF, assinar sem editar com a assinatura do gov.br (assinador.iti.br, conta prata ou ouro) ou com certificado ICP-Brasil, e enviar o PDF assinado; a tela mostra o resultado da conferência da SPEC 6.2. A reivindicação de uma persona pré-cadastrada também passa por este passo.
6. **Pagamento:** anuidade da Verificada, R$ 9,99, pelo Mercado Pago (Pix ou cartão). O registro só fica ativo depois do pagamento. As chaves da persona são geradas do lado do dono, e só a chave pública é enviada.

Reivindicar um registro pré-cadastrado usa o mesmo passo a passo, começando no passo 5, com os dados do registro já preenchidos.

## 7. Área do dono

### 7.1 Painel

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [Census]  Minhas personas  Cobrança  Equipe  API  Conta      [Sair]     │
├──────────────────────────────────────────────────────────────────────────┤
│  OK COMPUTER INFORMATICA LTDA · Plano Verificada                         │
│                                                                          │
│  ⚠ 1 canal falhou na última conferência (Cláudio · Instagram) [Resolver] │
│  ⓘ Renovação do Cláudio vence em 13/12/2027                              │
│                                                                          │
│  Persona        Número               Nível        Situação  Válida até   │
│  Cláudio        PER-BR-2026-000001   Verificada   Ativa     13/12/2027   │
│  Cláudia        PER-BR-2027-000412   Verificada   Ativa     02/03/2028   │
│  [+ Nova persona]   [Reivindicar uma persona existente]                  │
└──────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Página da persona (visão do dono)

Abas: **Perfil público · Canais · Chaves · Dados privados · Documentos · Histórico**

| Aba | O que o dono vê e faz |
| --- | --- |
| Perfil público | Edita nome, foto, galeria, amostra de voz, descrição, limites, motor. Prévia da página pública. Mudanças de nome e de motor entram no histórico público. |
| Canais | Acrescenta ou remove canais, vê a situação da comprovação e a próxima reconferência, pega os registros DNS e os tokens. |
| Chaves | Lista das chaves da persona com a situação; acrescentar, aposentar, informar chave comprometida. |
| Dados privados | Email e telefone de contato, endereço, opção de mostrar ou não o nome da pessoa física. Só aparecem aqui. |
| Documentos | Baixar as declarações de registro assinadas, as consultas à Receita Federal e as faturas. |
| Perfil público: carteira | Baixar a carteira da persona em PDF assinado (SPEC 12.4). Só para persona registrada e ativa. Cada download emite uma carteira nova e a anterior deixa de valer. |
| Histórico | Histórico completo, incluindo eventos privados (acessos, mudanças na equipe). |

Ações: renovar, pausar (suspender a pedido do dono), transferir para outro dono, encerrar, pedir a transferência do token na cadeia para a própria carteira.

### 7.3 Equipe e API (**[Sugestão]** futuro plano para empresas)

- Equipe: convidar pessoas por email, com os papéis `admin`, `editor`, `viewer`.
- API: criar e revogar chaves de API, ver o uso, ler a documentação da API.

---

## 8. Notas visuais **[Sugestão]**

- Sóbrio e institucional, como o registro.br e os sites de cartório e governo: fundo branco, uma cor forte da marca, bastante espaço.
- Cores dos selos: Verificada verde, Não verificada cinza, Pré-cadastrada cinza-azulado, Suspensa e Revogada vermelho. A cor nunca é o único sinal; todo selo tem o seu texto.
- O perfil público cabe bem impresso numa folha A4, para poder ser anexado a documentos.
- Pensado primeiro para o celular: a maioria das consultas virá do telefone, muitas vezes de um link no WhatsApp ou de um QR code.
