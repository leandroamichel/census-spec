# Census Registry

**An open standard for registering AI personas, each bound to a responsible owner who signs a membership contract.**

> Draft v0.1. The registry will run at [census.ia.br](https://census.ia.br).

Census is a public registry for AI personas: assistants, virtual influencers, companion AIs and other characters that talk to people on behalf of a company or a person. Anyone can look up a name, number, phone, website or social handle and see whether the persona is registered, who is responsible for it, and which channels are official.

## Documents

| Document | English | Português |
| --- | --- | --- |
| Specification | [en/SPEC.md](en/SPEC.md) | [pt-BR/SPEC.md](pt-BR/SPEC.md) |
| Main screens (wireframes) | [en/SCREENS.md](en/SCREENS.md) | [pt-BR/TELAS.md](pt-BR/TELAS.md) |

The English version is the reference text.

## Examples

| File | What it shows |
| --- | --- |
| [examples/persona-record.json](examples/persona-record.json) | Public record of a persona |
| [examples/owner-area.json](examples/owner-area.json) | Private part of the same record, seen only by the owner |
| [examples/agent-registration.json](examples/agent-registration.json) | ERC-8004 agent registration file with the Census extension |
| [examples/preregistration-seed.json](examples/preregistration-seed.json) | First list of existing personas to pre-register |

Values such as CNPJ, phone numbers, keys and contract addresses in the examples are placeholders, except in the pre-registration list, where CNPJs come from Receita Federal.

## In short

- Every persona has a responsible owner: a natural person (CPF) or a company (CNPJ).
- To create or claim a persona, the owner signs the membership contract with a gov.br signature or an ICP-Brasil certificate and uploads it. The signed contract is the proof of identity.
- Open standard, central validation, like registro.br and the ICP-Brasil certificate authorities.
- Verified level: signed contract, at least one official channel proven, annual fee of R$ 9.99.
- Existing brand personas are pre-registered from public sources, ready for the owner company to claim.
- Each record is anchored on a public blockchain, compatible with ERC-8004. Personal data stays off-chain (LGPD).
- Customers never need a crypto wallet.

## License

The specification, screens and examples are licensed under [CC BY 4.0](LICENSE): you may use and adapt them, citing "Census Registry (census.ia.br)". The Census name and the PER registration numbers are not covered by this license.

## Feedback

Comments on the specification are welcome as GitHub issues, in English or Portuguese. Validation of records is done only by the Registry Operator.

---

# Registro Census (português)

**Um padrão aberto para registrar personas de IA, cada uma ligada a um dono responsável que assina um contrato de adesão.**

> Rascunho v0.1. O registro vai funcionar em [census.ia.br](https://census.ia.br).

O Census é um registro público de personas de IA: assistentes, influenciadores virtuais, IAs de companhia e outros personagens que falam com pessoas em nome de uma empresa ou de alguém. Qualquer pessoa pode consultar um nome, número, telefone, site ou perfil e ver se a persona é registrada, quem responde por ela e quais canais são oficiais.

Os documentos estão na tabela acima: [pt-BR/SPEC.md](pt-BR/SPEC.md) (especificação) e [pt-BR/TELAS.md](pt-BR/TELAS.md) (telas). A versão em inglês é o texto de referência.

- Toda persona tem um dono responsável: pessoa física (CPF) ou empresa (CNPJ).
- Para criar ou reivindicar uma persona, o dono assina o contrato de adesão com a assinatura do gov.br ou com certificado ICP-Brasil e envia de volta. O contrato assinado é a prova de identidade.
- Padrão aberto, validação central, como o registro.br e as autoridades certificadoras da ICP-Brasil.
- Nível Verificada: contrato assinado, pelo menos um canal oficial comprovado e anuidade de R$ 9,99.
- Personas de marca que já existem são pré-cadastradas a partir de fontes públicas, prontas para a empresa dona assumir.
- Cada registro é ancorado numa blockchain pública, compatível com o ERC-8004. Dados pessoais ficam fora da cadeia (LGPD).
- O cliente nunca precisa de carteira cripto.

O texto, as telas e os exemplos estão sob a licença [CC BY 4.0](LICENSE): podem ser usados e adaptados citando "Registro Census (census.ia.br)". O nome Census e os números de registro PER não fazem parte da licença.

Comentários sobre a especificação são bem-vindos como issues no GitHub, em português ou inglês. A validação dos registros é feita só pelo Operador do Registro.
