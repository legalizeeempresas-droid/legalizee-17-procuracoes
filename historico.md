# Histórico - Legalizee 17 Procurações

## [2026-03-05] - Inicialização
- Atualizado `metadata.json` com nome e descrição do app.
- Criado `todo.md` para acompanhamento de tarefas.
- Criado `historico.md` para registro de alterações.
- Instaladas dependências: `jspdf`, `react-markdown`, `clsx`, `tailwind-merge`.
- Definidos tipos em `src/types.ts` e constantes em `src/constants.ts`.
- Implementado `GeminiService` em `src/services/geminiService.ts`.
- Criada função utilitária `cn` em `src/lib/utils.ts`.
- Criados componentes base: `Button`, `Card`, `Input`, `Select`, `Textarea`.
- Implementada lógica principal em `App.tsx` com 4 etapas (Seleção, Formulário, Geração, Preview).
- Adicionada funcionalidade de exportação para PDF usando `jspdf`.
- Criada página de testes para validação das funcionalidades.
- Adicionada seção de upload de documentos.
- Refinado tema visual azul e animações com `motion`.

## [2026-03-07] - Simplificação do Fluxo
- Removidos campos de Nacionalidade e Estado Civil do formulário de Outorgante e Outorgado.
- Removido campo de descrição manual de poderes.
- Atualizado serviço de IA para gerar automaticamente todos os poderes permitidos com base no tipo de procuração selecionado.

## [2026-03-07] - Exportação e Formatação
- Adicionada funcionalidade de "Copiar Texto" para a área de transferência.
- Implementada exportação para Word (.docx) usando a biblioteca `docx`, com fonte Verdana e margens de 2.5cm.
- Atualizada exportação para PDF para seguir o padrão A4 com margens de 2.5cm.
- Adicionados novos ícones e botões de ação na tela de visualização.

## [2026-03-07] - Segurança e Integridade
- Implementado **ANTI-HALLUCINATION GUARD** nas instruções do sistema da IA, proibindo invenção de dados e priorizando fontes oficiais (Receita Federal, SEFAZ, etc.).
- Implementado protocolo **SECURITY RENEWAL** que realiza uma revalidação automática de segurança a cada 7 dias, bloqueando respostas especulativas se a validação estiver expirada.
- Adicionado banner visual de alerta durante a execução do protocolo de segurança.

## [2026-03-07] - Privacidade e Segurança de Dados
- Implementada regra de limpeza total: ao clicar em "Nova Procuração", todos os dados digitados (Outorgante, Outorgado, Local, Data) são permanentemente apagados do estado da aplicação.
- Garantido que nenhum dado sensível seja persistido localmente ou em cache após o encerramento da sessão ou reinício do fluxo.

## [2026-03-08] - Formatação Jurídica Específica
- Reestruturada a ordem do documento: Outorgantes -> Outorgados -> Poderes -> Validade.
- Implementada cláusula de LGPD como observação final com fonte tamanho 7 no Word.
- Atualizadas instruções da IA para garantir a nova hierarquia e estrutura do documento.

## [2026-03-08] - Templates de Qualificação e Múltiplos Outorgados
- Implementado novo modelo de qualificação para **OUTORGANTE** (Pessoa Jurídica representada por sócio) seguindo o template oficial.
- Implementado novo modelo de qualificação para **OUTORGADO** (Pessoa Física) seguindo o template oficial.
- Adicionada funcionalidade para incluir múltiplos outorgados de forma opcional no formulário.
- Atualizado o serviço Gemini para processar a nova estrutura de dados e templates de texto.

## [2026-03-08] - Otimização LGPD e Regras Junta Comercial
- Reduzido o texto da observação LGPD para torná-lo mais conciso e ocupar menos espaço.
- Implementada estilização visual na UI para exibir a LGPD em fonte reduzida (9px).
- Adicionada instrução específica para procurações da **Junta Comercial**: agora o sistema identifica a Junta do estado do CNPJ e inclui cláusula de abrangência nacional conforme normas do DREI.

## [2026-03-08] - Suporte a Outorgante Pessoa Física (PF)
- Implementada alternância entre **Pessoa Física (PF)** e **Pessoa Jurídica (PJ)** para o Outorgante.
- O sistema agora oculta campos de "Empresa", "CNPJ" e "Representante" quando o outorgante é PF, utilizando um template de qualificação simplificado.
- Atualizada a lógica do Gemini para detectar o tipo de outorgante e gerar o texto correspondente sem informações desnecessárias.

## [2026-03-10] - Marcador de Acesso Digital
- Implementado contador de visitantes persistente utilizando Express e SQLite no backend.
- Adicionado componente visual no canto inferior direito com estilo "número digital" na cor laranja neon.
- Integrado o contador em todas as visualizações do aplicativo (App e Página de Testes).
- Adicionado caso de teste para o contador de visitantes na página de testes para validação de integridade.

## [2026-03-14] - Correção de Arquitetura (Vanilla JS)
- Sistema completamente reescrito para funcionar em um único arquivo `index.html`.
- Removidos React, Node.js, Express, SQLite, TypeScript, Tailwind e Framer Motion.
- Implementado HTML5, CSS3 e Vanilla JS puros.
- Todas as funcionalidades mantidas (geração de procuração, exportação PDF/Word, alternância PF/PJ, contador de acessos via `sessionStorage`).
- Regras anti-alucinação e de privacidade mantidas e reforçadas no prompt do Gemini.
- **Correção na Geração de Procuração:** Adicionada validação de campos obrigatórios, tratamento de `undefined` (substituído por "Não informado"), redução drástica do tamanho do prompt para evitar timeout, tratamento de erros aprimorado com mensagens amigáveis e logs detalhados no console.
- **Correção de Autenticação da API (Erro 403):** Corrigido problema no `vite.config.ts` onde a chave da API do Gemini (`GEMINI_API_KEY`) não estava sendo injetada corretamente no ambiente de produção/preview, resultando em erro de "unregistered callers". Adicionada validação extra no frontend para alertar o usuário caso a chave não esteja configurada.
- **Configuração de Chave de API:** Adicionada a chave de API fornecida pelo usuário no arquivo `.env` e configurado o `vite.config.ts` para carregar a chave corretamente via `loadEnv`.
- **Campo de Chave de API Manual:** Implementado um novo card de "Configurações de Sistema" que permite ao usuário inserir sua própria chave de API Gemini diretamente na interface. A chave é salva no `localStorage` do navegador para persistência e sobrescreve a chave padrão do ambiente se fornecida.
- **Refinamento de Diagnóstico de API:** Adicionada lógica de log detalhada no console do navegador para identificar qual fonte de chave de API está sendo utilizada (Input, LocalStorage ou Environment) e validar o formato básico da chave, ajudando a diagnosticar erros 403 (unregistered callers).

