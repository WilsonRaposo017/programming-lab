# Criativos Manager — aplicação local HTML/CSS/JavaScript

Abra `index.html` no Chrome ou Edge. Não é necessário instalar Node.js, npm ou qualquer dependência.

## Acesso de demonstração

- E-mail: `admin@criativos.ao`
- Palavra-passe: `Criativos@2026`

## O que está funcional

- Login demonstrativo, navegação e interface responsiva.
- Gestão de clientes e catálogo de serviços.
- Emissão de documentos comerciais, itens, descontos e cálculo de totais.
- Registo de pagamentos totais/parciais e saldo em aberto.
- Geração de PDF: no documento, escolha **Gerar PDF** e, na impressão do navegador, **Guardar como PDF**.
- Configuração dos dados que aparecem no PDF, auditoria e exportação de backup JSON.
- Dados guardados no navegador do computador com `localStorage`.

## Marca e documento de referência

O logótipo oficial fornecido em `Creativos Digitals Solutions/Imagens/LOGO.jpg` está integrado no login, menu lateral e documento PDF. A aplicação também utiliza a fonte Montserrat fornecida. Os dados de pagamento e o formato `LT-AAAA-####` foram ajustados a partir da fatura de referência; pode alterá-los em **Configuração**.

## Limites importantes

Esta é uma aplicação estática local: o login não oferece segurança real, não há utilizadores reais, servidor, base de dados central, permissões de servidor, backups automáticos nem emissão fiscal certificada. Os PDFs são documentos comerciais internos. A versão de produção usará a mesma interface como referência, mas com uma API, PostgreSQL, autenticação segura, auditoria no servidor e validação fiscal aplicável.
