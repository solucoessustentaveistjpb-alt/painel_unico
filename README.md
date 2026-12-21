# Painel Único TJPB

Ferramenta estática de página única para o Cartório Unificado Cível do Tribunal de Justiça da Paraíba. Roda no navegador e reúne consulta de processos por subdígito, atalhos institucionais, apoio à redação de minutas e acompanhamento de produtividade a partir de relatórios do PJe.

## Acesso

O painel está publicado no GitHub Pages:

https://solucoessustentaveistjpb-alt.github.io/painel_unico/

Abra o endereço, autentique-se na tela inicial e informe o primeiro nome para entrar. O uso em computador ou celular é feito pelo mesmo link.

## Funcionalidades e uso

### Consulta de processos

- **Busca individual:** informe o número CNJ com 20 dígitos. O painel extrai o subdígito e mostra o servidor responsável e a equipe.
- **Busca em lote:** cole uma lista de processos ou importe arquivo `.txt` ou `.csv`, processe o lote e exporte o resultado em planilha Excel. Também é possível pedir um parecer executivo da distribuição na Estação IA.

### Balcão e serviços

Atalhos para ponto remoto, balcão virtual, ouvidoria, chamados de TI, portais institucionais do TJPB, ferramentas de pesquisa jurídica e Google Workspace. Os links abrem em nova aba.

### Estação IA do cartório

Modelos rápidos para certidão de decurso de prazo, ato ordinatório, trânsito em julgado e ofício requisitório. A geração de minuta usa a API da OpenAI: o usuário informa a própria chave, que fica salva apenas no navegador e é enviada somente para a OpenAI. A resposta pode ser copiada.

### Gestão de produtividade

1. Cole os dados do relatório do PJe ou importe planilha `.xlsx`, `.xls` ou `.csv`.
2. Defina a meta em dias e a data do relatório.
3. Analise e distribua os processos.
4. Confira totais, inconsistências e a visão por equipes.
5. Importe uma planilha mais recente para comparar o que avançou e o que permanece pendente.
6. Consulte gargalos, alertas e jurimetria histórica.

É possível exportar a visão geral e as equipes em `.xlsx` ou `.csv`, e baixar o diagnóstico em relatório de texto.

### Manual e acessibilidade

A aba **Manual & Suporte** descreve o cálculo do subdígito e a tabela de distribuição. O botão **Acessibilidade** abre ajustes de fonte, contraste, leitura, Libras e demais recursos de apoio.

Há também alternância entre tema claro e escuro.

## Dados, backup e importação

O painel não envia os dados de trabalho para um servidor próprio. Tudo permanece no navegador em uso.

| Onde | O que fica salvo |
| --- | --- |
| `localStorage` | Tema, primeiro nome, preferências de acessibilidade e chave da API OpenAI |
| IndexedDB (`GestorCivelDB`) | Sessões de produtividade, identificadas pela data do relatório |

Na gestão de produtividade:

- **Salvar** grava a sessão da data selecionada no IndexedDB.
- **Carregar** e **Histórico** reabrem sessões já gravadas.
- **Limpar** esvazia a tela e mantém o histórico.
- **Excluir Tudo** apaga os dados daquela data no banco local.

Não há exportação automática do banco local. Para guardar cópia fora do navegador, exporte as planilhas e os relatórios gerados pelo painel. A importação de dados de trabalho é feita pelos arquivos e textos colados nas telas de consulta em lote e de produtividade.

Limpar os dados do site no navegador apaga o que estiver salvo localmente.

## Estrutura de arquivos

```
painel_unico/
├── index.html                 # Painel completo (interface, regras e scripts)
├── README.md                  # Esta documentação
├── .nojekyll                  # Evita processamento Jekyll no GitHub Pages
└── .github/workflows/static.yml  # Publicação automática no GitHub Pages
```

O `index.html` concentra HTML, CSS e JavaScript. Bibliotecas de interface, planilhas e gráficos são carregadas por CDN no próprio arquivo.

## Como atualizar

1. Altere o repositório em um branch de trabalho.
2. Abra um Pull Request para a branch `main`.
3. Após a mescla na `main`, o workflow `Deploy static content to Pages` publica o conteúdo no GitHub Pages.

Alterações mescladas na `main` atualizam o endereço publicado.
