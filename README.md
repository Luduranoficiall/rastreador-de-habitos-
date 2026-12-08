# Rastreador de Hábitos

Produto digital da Luduranoficiall para acompanhar hábitos diários, sequências e constância, direto no navegador, sem instalar nada e sem criar conta.

## O que é

Uma página única que funciona como um quadro pessoal de hábitos. Você cria cada hábito com nome e cor própria, marca os dias em que cumpriu e acompanha a evolução em duas visões: semanal, para o controle do dia a dia, e mensal, para enxergar a constância ao longo do tempo. Os indicadores do topo e o painel de desempenho mostram, por hábito, a sequência atual, a melhor sequência, o total de marcações e o percentual de dias cumpridos no mês exibido.

## Funcionalidades

- Criação de hábitos com nome personalizado e cor de identificação.
- Marcação de dias com um toque, na visão semanal ou no calendário mensal.
- Estatísticas por hábito: sequência atual, melhor sequência, total de marcações e percentual no mês.
- Navegação entre semanas e meses para revisar períodos anteriores.
- Impressão ou salvamento em PDF do acompanhamento.
- Dados salvos apenas no navegador do próprio usuário, com privacidade total.

## Como usar

Abra o arquivo index.html em qualquer navegador moderno, ou acesse a demonstração pública a partir da página de produtos da Luduranoficiall: https://www.luduranoficiall.com/produtos

1. Digite o nome do hábito no campo indicado e escolha uma cor.
2. Clique em Adicionar hábito.
3. Marque cada dia cumprido na grade semanal ou confira o mês no calendário.
4. Acompanhe as sequências e o desempenho no painel inferior.

## Como rodar localmente

Nenhuma instalação é necessária. Basta baixar o repositório e abrir o arquivo index.html no navegador. Para servir por um servidor local, qualquer servidor estático simples funciona, por exemplo:

```bash
python3 -m http.server 8000
```

Depois, acesse http://localhost:8000 no navegador.

## Tecnologias

Página única em HTML, CSS e JavaScript puro, sem dependências externas e sem etapa de build. Os dados ficam gravados no armazenamento local do navegador (localStorage), então o produto funciona offline depois do primeiro acesso e roda bem em celular e computador.

## Sobre

Desenvolvido pela Luduranoficiall, empresa de software de São José dos Campos, SP, com atendimento 100% remoto para todo o Brasil.
CNPJ MEI 65.222.435/0001-26
Site: https://www.luduranoficiall.com
