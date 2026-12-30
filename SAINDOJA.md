# Saindo Já Suporte

Este repositório é uma cópia modificada do [RustDesk](https://github.com/rustdesk/rustdesk), versão 1.5.5, feita pelo Saindo Já para o suporte remoto aos seus clientes. O RustDesk é de código aberto, sob a licença AGPL-3.0 (arquivo `LICENCE`), e esta cópia continua sob a mesma licença, com o código público aqui.

RustDesk é marca dos seus autores. Este programa não é feito, mantido nem apoiado por eles.

## O que foi modificado

O ramo `saindoja` parte da etiqueta `1.5.5` e muda só isto:

- `saindoja.json` (novo): as opções fixas do programa.
- `src/common.rs`: `load_custom_client()` passa a aplicar o `saindoja.json`, embutido na compilação, e deixa de ler o `custom.txt`. O corpo de `read_custom_client()` virou `apply_custom_client()`, para as duas entradas passarem pelo mesmo código.
- `.github/workflows/`: saem os fluxos do projeto original e entra a compilação só do Windows (`saindoja.yml`, `saindoja-build.yml`).

## O que o programa faz de diferente

- **Só recebe acesso**, menos quando é aberto com `--connect <número>`: é assim que o aplicativo do Saindo Já abre, no computador do atendente, a tela do cliente que permitiu o acesso. Esse processo só sai, não recebe.
- **Fala só com o servidor do Saindo Já**, com a chave pública dele. Quem tem o programa não troca o servidor.
- **Todo acesso é aprovado por um clique** de quem está na frente do computador. Não existe senha.
- **Sem configurações, sem conta, sem catálogo de endereços e sem instalação.**

- **Nome próprio** (`SaindoJaSuporte`): guarda as suas configurações separado de um RustDesk que já exista no computador.
- **Sem descoberta na rede local e sem túnel de portas.** Uma sessão parada por 20 minutos cai sozinha.

## Como ele é usado

Ele não é entregue sozinho. Vai dentro do aplicativo de computador do Saindo Já, que o liga sem janela só depois que a pessoa da loja permite o suporte, e o desliga no fim. `saindoja-prova.yml` abre o programa compilado num Windows limpo para conferir que ele liga sem janela e se registra no servidor.

## Ainda não está pronto para clientes

Os arquivos não têm assinatura digital. O ícone é o do Saindo Já.
