# Criativos Manager — protótipo local HTML/CSS/JavaScript

Abra `index.html` no Chrome ou Edge. Não é necessário instalar Node.js, npm ou dependências.

## Acesso

A demonstração abre sem palavra-passe. Este ecrã não é um sistema de autenticação e não protege os dados.

## O que está incluído

- Interface local para clientes e catálogo de serviços.
- Criação de documentos comerciais e cálculo de totais.
- Registo local de pagamentos e saldos.
- Geração de PDF pelo navegador.
- Configuração dos dados apresentados nos documentos.
- Registo de actividade e exportação de cópia JSON.
- Armazenamento no navegador através de `localStorage`.

## Marca e documentos

O logótipo e a fonte Montserrat fornecidos no repositório estão integrados na interface. Os dados da empresa e os dados de pagamento devem ser preenchidos manualmente em **Configuração**. Não são incorporados números de conta ou dados bancários no código.

## Limites de segurança e utilização

Esta é uma aplicação estática de demonstração. Não tem autenticação real, servidor, base de dados central, permissões de servidor, encriptação dos dados locais ou backups automáticos.

Não introduza palavras-passe, dados pessoais de clientes, NIF reais, IBAN, documentos ou informação financeira confidencial. Qualquer pessoa com acesso ao mesmo perfil do navegador pode consultar ou alterar os dados guardados localmente.

Os PDFs são documentos comerciais internos e não constituem facturas fiscais certificadas.

A versão de produção deve usar autenticação no servidor, base de dados com controlo de acesso, validação de permissões no backend, registos de auditoria protegidos e gestão segura de segredos.
