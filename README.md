# LGPD e retenção de dados no setor bancário

Corpus de atos normativos brasileiros para pesquisa e recuperação aumentada por geração (RAG). Pesquisa realizada em **26 de novembro de 2026**, com fontes oficiais da Câmara dos Deputados, do Banco Central do Brasil, da ANPD e do Ministério da Justiça e Segurança Pública.

## Onde começar

- [Catálogo de fontes oficiais](<referencias/Catálogo de fontes oficiais.md>) — lista os atos, as edições consultadas e os links para a íntegra local e a publicação oficial.
- [Índice de retenção e expurgo](<referencias/Índice de retenção e expurgo.md>) — localiza os dispositivos, prazos e marcos de contagem por classe de dados ou documento.
- [Dimensão do corpus](<referencias/Dimensão do corpus.md>) — detalha a quantidade de classes, arquivos e linhas.
- [LGPD, em texto integral](<legislacao/leis/Lei nº 13.709, de 14 de agosto de 2018.md>) — os arts. 15, 16 e 18 tratam do término do tratamento, da conservação e dos direitos de eliminação, anonimização e bloqueio.

## Estrutura

| Diretório | Conteúdo |
| --- | --- |
| `legislacao/leis/` | Leis ordinárias e complementares, incluindo LGPD, sigilo bancário, PLD/FT, Código de Defesa do Consumidor, Cadastro Positivo e Marco Civil da Internet. |
| `legislacao/decretos/` e `legislacao/emendas-constitucionais/` | Decreto do SAC, digitalização, guarda de registros na internet e proteção constitucional dos dados pessoais. |
| `normas/BCB/`, `normas/CMN/`, `normas/ANPD/` e `normas/conjuntas/` | Íntegra dos atos setoriais, com regulamentos anexos quando publicados com o ato. |
| `legislacao/historico/` e `normas/vigencia-futura/` | Atos com relevância histórica ou com os dispositivos centrais para esta pesquisa sujeitos a vigência futura. |
| `referencias/` | Catálogo, índice de dispositivos e figuras originais de anexo que a fonte publicou como imagem. |

## Ingestão no RAG

1. Carregue os arquivos `.md` de `legislacao/` e `normas/` em UTF-8. Cada arquivo contém um ato integral no corpo e metadados YAML no início. O nome segue a epígrafe do ato. A barra de `CD/ANPD` vira hífen no nome do arquivo para compatibilidade com Windows.
2. Divida o corpo por artigo e acrescente a cada trecho o identificador, o título, a seção ou o anexo, o dispositivo e a URL oficial. As âncoras `art-…` preservam links diretos. Nos anexos com numeração reiniciada, âncoras repetidas recebem sufixo. Mantenha parágrafos e incisos junto ao caput sempre que couberem no trecho.
3. Use `status_na_data_de_consulta`, `data_versao` quando disponível e `aplicabilidade` para recuperação temporal. A data de atualização da fonte e a data de entrada em vigor têm significados distintos. Observe as notas de vigência, alterações e revogações de cada dispositivo e as passagens riscadas na fonte.
4. Ao responder sobre um prazo, cite ato e dispositivo, indicando a categoria de dados, o destinatário da obrigação, o evento que inicia a contagem e as exceções aplicáveis. Use o índice como apoio à busca. O texto integral e a redação vigente na data do fato fundamentam a resposta.

## Escopo e método

A seleção cobre regras federais de término do tratamento, conservação, descarte, sigilo, identificação de clientes, contas, ouvidoria, incidentes, fraude, crédito, Pix, Open Finance, câmbio e outros serviços regulados com regras específicas de guarda. O enquadramento depende do produto, do tipo de instituição, do papel do agente e do evento analisado. A pesquisa é temática e se concentra nas normas identificadas nesse recorte.

Foi priorizado o texto compilado oficial. Para atos cujo portal do BCB entrega o texto atualizado em PDF, a conversão recompõe as quebras de linha e as tabelas. Os metadados `fonte_oficial` e `texto_fonte` apontam para a ficha oficial e para o texto utilizado. Notas editoriais de alterações de redação e de vigência da fonte foram mantidas quando aparecem junto aos dispositivos.
