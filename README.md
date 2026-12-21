# SEV-Relatoria

Solução Eletrônica de Votos para o trabalho do(a) Relator(a) do Tribunal de Justiça da Paraíba, antes, durante e depois da sessão de julgamento.

A aplicação roda no navegador, em um único arquivo HTML. Ela organiza a pauta, importa minutas, permite revisar o voto e registrar o resultado de cada processo.

## Acesso

Site no GitHub Pages:

https://robsonaraujo3103-sys.github.io/sev_relator/

O repositório não tem `index.html`. A página da aplicação é o arquivo HTML da raiz, aberto neste endereço:

https://robsonaraujo3103-sys.github.io/sev_relator/solu_o_eletr_nica_de_votos_tjpb%20(13).html

Também é possível abrir esse arquivo HTML direto no navegador. A página carrega bibliotecas pela internet (Tailwind CSS, PDF.js, Mammoth, JSZip e Lucide).

## Principais funcionalidades

- Configurar órgão julgador, relator(a), data, modalidade da sessão e número inicial da pauta (até 500 processos).
- Importar um voto ou vários arquivos de uma vez (`.pdf`, `.docx`, `.doc`, `.docm`, `.dot`, `.dotx`, `.odt`, `.txt`, `.html`).
- Extrair do arquivo o número CNJ, a classe, as partes, o assessor e indícios de prioridade ou sustentação oral.
- Sugerir o resultado do julgamento a partir do dispositivo, da ementa ou do corpo do voto.
- Filtrar e buscar a pauta, marcar prioridade, sustentação oral e adiamento, e registrar o resultado (provido, improvido, parcial, não conhecido, extinção e equivalentes).
- Editar o voto em um editor no formato A4, com modo de correção em vermelho, citação longa e restauração do texto original.
- Exportar o voto corrigido em `.docx`, `.odt`, `.doc` ou impressão PDF A4.
- Gerar a ata da sessão para copiar e colar.
- Abrir atalhos para sistemas institucionais, Google Workspace e ferramentas de pesquisa.
- Usar o assistente de IA da própria tela, que consulta a API do Google Gemini quando houver chave salva no navegador.
- Alternar tema claro e escuro.

## Como usar

1. Abra a aplicação e confira órgão, relator(a), data e modalidade da sessão.
2. Importe um voto ou o lote da pauta.
3. Selecione o processo na lista, revise os dados e edite a minuta se precisar.
4. Salve o voto e registre o resultado na lista da pauta.
5. Exporte o voto corrigido e, ao final, gere a ata ou o backup da sessão.

## Dados salvos, backup e importação

Os dados ficam no `localStorage` do navegador, neste computador e neste perfil.

O navegador guarda:

- a pauta, os votos e as configurações da sessão;
- o tema claro ou escuro;
- o perfil do motor de aprendizado adaptativo;
- a chave da API do Gemini, se ela tiver sido gravada no navegador.

Para backup e restauração:

- **Exportar Sessão (.pir)** gera um arquivo JSON com o estado da sessão.
- **Carregar Sessão (.pir)** restaura esse arquivo (também aceita `.json`).
- No painel **Adaptativo**, **Exportar JSON** baixa o perfil de aprendizado.

Limpar os dados do navegador apaga a pauta local. Exporte a sessão antes de trocar de computador ou de navegador.

## Estrutura do repositório

```text
README.md
solu_o_eletr_nica_de_votos_tjpb (13).html
```

O HTML concentra interface, estilos e lógica. Não há pasta de código, build nem dependências instaladas no repositório.

## Como atualizar

1. Altere o arquivo HTML da aplicação.
2. Envie a alteração e mescle na branch `main`.
3. O GitHub Pages publica a versão atualizada a partir da `main`.
