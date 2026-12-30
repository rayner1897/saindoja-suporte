# Saindo Já Suporte

Este repositório é uma cópia modificada do [RustDesk](https://github.com/rustdesk/rustdesk), versão 1.5.5, feita pelo Saindo Já para o suporte remoto aos seus clientes. O RustDesk é de código aberto, sob a licença AGPL-3.0 (arquivo `LICENCE`), e esta cópia continua sob a mesma licença, com o código público aqui.

RustDesk é marca dos seus autores. Este programa não é feito, mantido nem apoiado por eles.

## O que foi modificado

O ramo `saindoja` parte da etiqueta `1.5.5` e muda só isto:

- `saindoja.json` (novo): as opções fixas do programa.
- `src/common.rs`: `load_custom_client()` passa a aplicar o `saindoja.json`, embutido na compilação, e deixa de ler o `custom.txt`. O corpo de `read_custom_client()` virou `apply_custom_client()`, para as duas entradas passarem pelo mesmo código.
- `.github/workflows/`: saem os fluxos do projeto original e entra a compilação só do Windows (`saindoja.yml`, `saindoja-build.yml`).

## O que o programa faz de diferente

- **Só recebe acesso.** Não controla outros computadores.
- **Fala só com o servidor do Saindo Já**, com a chave pública dele. Quem tem o programa não troca o servidor.
- **Todo acesso é aprovado por um clique** de quem está na frente do computador. Não existe senha.
- **Sem configurações, sem conta, sem catálogo de endereços e sem instalação.**

## Ainda não está pronto para clientes

O nome e o ícone ainda são os do RustDesk. Antes de entregar a qualquer cliente, o programa ganha nome e ícone próprios. Até lá, serve só para teste interno.

## Compilar

Em Actions, rodar **Saindo Já Suporte (Windows)**. O resultado sai como artefato da execução: a pasta do programa e o executável único.
