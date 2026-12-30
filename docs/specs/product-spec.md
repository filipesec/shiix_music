# Especificação do produto — app de música

**Status:** rascunho para validação  
**Plataforma inicial:** Flutter (Android e iOS; outras plataformas a confirmar)

## 1. Visão

O app permite descobrir músicas enviadas pela comunidade, organizar playlists, compartilhar conteúdo, criar espaços privados para famílias de até cinco pessoas e baixar músicas para ouvir sem conexão. A API mantém os dados compartilhados e sincroniza as alterações com os dispositivos.

## 2. Papéis e acesso

| Papel | Permissões principais |
|---|---|
| Visitante | Explorar conteúdo público e ouvir conteúdo permitido; ações que alteram dados exigem conta. |
| Usuário | Enviar e gerenciar as próprias músicas e playlists; participar de famílias; salvar e baixar conteúdo conforme as permissões. |
| Administrador | Gerenciar usuários, conteúdo, famílias, denúncias e configurações globais. Ações administrativas devem ser auditadas. |

O papel administrativo é atribuído por mecanismo seguro no servidor. Um usuário comum não pode promover a própria conta.

## 3. Escopos de conteúdo

- **Público:** música enviada sem família fica disponível na biblioteca pública após validações e eventual moderação.
- **Família:** música ou playlist vinculada a uma família fica visível aos membros autorizados dessa família.
- **Privado:** dados pessoais e rascunhos de upload ficam visíveis apenas ao proprietário e à administração autorizada.
- Uma música pertence a um único escopo por vez. Mover uma música entre escopos requer autorização e deve atualizar o acesso offline dos dispositivos.

## 4. Funcionalidades

### 4.1 Conta e sessão

- Cadastro, login, logout, recuperação de acesso e edição de perfil.
- Sessões renováveis e revogáveis; acesso a recursos privados sempre validado pela API.
- Exclusão de conta com tratamento definido para conteúdo enviado, playlists e autoria.

### 4.2 Biblioteca e descoberta

- Navegar e pesquisar por título, artista, álbum e gênero.
- Filtrar e ordenar resultados; paginar listas grandes.
- A biblioteca pública inclui apenas músicas do escopo público, nunca músicas restritas a famílias.
- Ver detalhes, capa, autoria, duração e disponibilidade para reprodução/transferência.

### 4.3 Envio e gerenciamento de músicas

- Usuário autenticado pode enviar arquivo de áudio, capa e metadados (título obrigatório; artista, álbum e gênero opcionais).
- O usuário escolhe público ou uma família da qual seja membro e tenha permissão de contribuição.
- O servidor valida tipo, tamanho, integridade e metadados, processa os arquivos e retorna estado do processamento.
- O autor pode editar ou remover o próprio conteúdo. Remoção e mudança de escopo propagam-se na próxima sincronização.
- O conteúdo pode passar por denúncia, revisão e remoção administrativa. O app deve informar estados como aguardando processamento, publicado, rejeitado ou removido.

### 4.4 Playlists e compartilhamento

- Criar, editar, ordenar faixas e excluir playlists.
- Playlists têm escopo privado, público ou familiar. Uma playlist familiar só pode conter faixas acessíveis à família; uma pública só pode conter faixas públicas.
- Compartilhar playlist pública por link/deep link. Destinatários autenticados podem abrir a playlist; ações de edição continuam sujeitas ao papel e escopo.
- Usuário pode salvar uma playlist de outra pessoa na própria biblioteca sem se tornar proprietário da original.

### 4.5 Famílias

- Usuário pode criar uma família e convidar membros por convite revogável.
- Limite de cinco membros no total, incluindo o criador (decisão provisória).
- Papéis iniciais: proprietário e membro. O proprietário gerencia convites e membros; todos os membros podem adicionar música e criar playlists familiares, salvo configuração posterior.
- Um usuário pode pertencer a uma família por vez (decisão provisória).
- Remoção de membro revoga acesso a dados familiares e downloads protegidos na próxima conexão.
- Exclusão da família exige transferência de propriedade ou confirmação do proprietário e define o destino do conteúdo familiar.

### 4.6 Reprodução e offline

- Reproduzir conteúdo autorizado, com controles de fila, pausa, avanço e busca na faixa.
- Usuário pode baixar faixas elegíveis para armazenamento local e ouvir offline.
- Downloads incluem áudio e metadados mínimos; capa pode ser opcional ou configurável.
- O app informa espaço usado, progresso, falhas e opção de remover downloads.
- O app sincroniza alterações quando volta à rede. Conteúdo removido, privado ou cujo acesso expirou não deve permanecer reproduzível indefinidamente; o prazo offline e o comportamento sem conexão precisam ser definidos antes da implementação.
- Arquivos temporários e credenciais devem ser guardados com proteção adequada à plataforma.

### 4.7 Administração e moderação

- Painel administrativo para buscar usuários, músicas, playlists, famílias e denúncias.
- Administrador pode suspender/reativar usuários, revisar/remover conteúdo e consultar trilha de auditoria.
- Operações administrativas exigem autorização no servidor e registro de autor, horário, alvo e motivo.

## 5. Sincronização offline

“DeltaQ sync” é tratado neste rascunho como **sincronização incremental por alterações**. O nome de uma biblioteca/serviço específico não está definido.

- O dispositivo mantém cache local e um cursor de sincronização por conta/dispositivo.
- A API entrega alterações desde o cursor: novos/alterados e tombstones (itens removidos ou que perderam acesso).
- Operações locais ficam numa fila com identificador idempotente e são enviadas quando há conexão.
- A API valida novamente autenticação, autorização e versão do recurso no envio.
- Conflitos de metadados usam controle otimista por versão; a API devolve conflito com versões necessárias para reconciliação. Ordenação de playlist usa operação explícita de mover item.
- Upload/download binário pode ser retomável e separado do delta de metadados.
- Sincronização não pode conceder acesso por dados antigos em cache. Revogação é aplicada ao reconectar; a política de validade offline precisa ser escolhida.

## 6. Requisitos não funcionais

- Toda comunicação de rede usa TLS.
- Autorização é aplicada no servidor em cada operação e respeita escopo público/familiar/privado.
- Uploads têm limites configuráveis, validação de conteúdo e proteção contra abuso.
- Listas são paginadas; endpoints mutáveis aceitam idempotência onde há retry de rede.
- Erros têm formato consistente, código legível e identificador de correlação, sem expor segredos.
- Logs administrativos e de segurança não armazenam tokens nem URLs assinadas completas.
- A API deve oferecer versões compatíveis com o ciclo de atualização dos apps móveis.

## 7. Critérios de aceite iniciais

1. Usuário não autenticado não consegue criar ou alterar recursos.
2. Usuário A não consegue editar/remover conteúdo privado de B nem consultar conteúdo de família da qual não participa.
3. Música pública aparece na biblioteca geral; música familiar não aparece nela.
4. Uma família não aceita o sexto membro e a API retorna erro de capacidade claro.
5. Uma alteração offline é enviada uma vez mesmo com retry; conflitos não sobrescrevem silenciosamente a versão mais recente.
6. Remoções e revogações chegam como tombstones e atualizam o estado local na sincronização seguinte.
7. Administrador executa ações globais autorizadas e cada ação fica auditada.

## 8. Decisões em aberto

- “DeltaQ” significa um produto/serviço específico? Se sim, qual fornecedor e versão? Ou a intenção é apenas sync incremental/delta?
- Família: o limite inclui o proprietário? Um usuário pode estar em mais de uma família?
- Quem pode ouvir/baixar faixas públicas? Qual política de acesso offline após remoção, suspensão ou saída da família?
- Formatos, limites de tamanho/duração, transcodificação e qualidade de áudio.
- Provedor de autenticação, backend, banco, armazenamento de mídia e implantação.
- Compartilhamento de playlists: link público, link não listado, convite ou combinações?
- Processo de moderação, denúncias, termos de uso e confirmação de direitos sobre o áudio/capa.
- Exclusão de conta/família e destino do conteúdo enviado por seus membros.
