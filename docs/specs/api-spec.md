# Especificação da API — app de música

**Status:** rascunho alinhado à [especificação do produto](product-spec.md)  
**Estilo proposto:** REST/JSON sobre HTTPS, mídia em armazenamento de objetos e URLs de transferência de curta duração. Provedor e implementação ainda não definidos.

## 1. Convenções

- Prefixo: `/v1`.
- IDs opacos (UUID recomendado); timestamps UTC ISO 8601.
- Paginação por cursor: `limit` e `cursor`; resposta inclui `items` e `next_cursor`.
- Mutations retornam o recurso atualizado com `version` e `updated_at`.
- Recursos que aceitam retry devem aceitar `Idempotency-Key`.
- Recursos mutáveis podem exigir `If-Match` ou `version`; versão desatualizada retorna `409 Conflict`.
- Erro padrão: `{ "error": { "code": "...", "message": "...", "request_id": "...", "details": {} } }`.

## 2. Autenticação e autorização

- `Authorization: Bearer <access_token>` para endpoints autenticados.
- O token identifica usuário e sessão, mas autorização de papel e escopo é recalculada no servidor.
- Endpoint administrativo exige papel `admin`; o cliente não pode definir esse papel em requests de perfil.
- Respostas não devem revelar se um recurso privado existe quando o solicitante não tem acesso (404 recomendado).

## 3. Recursos principais

### User

`id`, `display_name`, `email` (privado), `avatar_url`, `role` (`user|admin`), `status`, `created_at`, `updated_at`.

### Track

`id`, `title`, `artist`, `album`, `genre_ids`, `duration_ms`, `owner_id`, `scope` (`public|family|private`), `family_id` (nulo fora de família), `cover_asset_id`, `audio_asset_id`, `processing_status`, `version`, `created_at`, `updated_at`.

Áudio e imagem são assets; o JSON não contém bytes nem caminhos locais do dispositivo.

### Playlist

`id`, `name`, `description`, `owner_id`, `scope` (`private|public|family`), `family_id`, `track_count`, `version`, timestamps.

Itens de playlist têm `id`, `track_id`, `position`, `added_by`, `created_at`.

### Family

`id`, `name`, `owner_id`, `member_count`, `member_limit` (5), `version`, timestamps.

Membership contém `family_id`, `user_id`, `role` (`owner|member`), `joined_at`.

## 4. Endpoints

### Conta

| Método e rota | Finalidade |
|---|---|
| `POST /auth/register` | Criar conta. |
| `POST /auth/login` | Iniciar sessão. |
| `POST /auth/refresh` | Renovar sessão. |
| `POST /auth/logout` | Revogar sessão atual. |
| `POST /auth/password/forgot` | Iniciar recuperação. |
| `POST /auth/password/reset` | Concluir recuperação com token temporário. |
| `GET /me` | Obter perfil atual. |
| `PATCH /me` | Atualizar campos editáveis do perfil. |
| `DELETE /me` | Solicitar exclusão de conta e aplicar política de retenção definida. |

### Catálogo e músicas

| Método e rota | Finalidade |
|---|---|
| `GET /tracks` | Consultar catálogo autorizado. Filtros: `q`, `genre_id`, `scope`, `owner_id`, `family_id`, `cursor`, `limit`. Sem filtro de família, inclui catálogo público apenas. |
| `POST /tracks` | Criar metadados de faixa e iniciar upload. |
| `GET /tracks/{track_id}` | Consultar faixa se pública ou autorizada ao solicitante. |
| `PATCH /tracks/{track_id}` | Alterar metadados/escopo com permissão e versão. |
| `DELETE /tracks/{track_id}` | Remover faixa própria ou administrativa; gera tombstone. |
| `POST /tracks/{track_id}/report` | Denunciar faixa com categoria e descrição opcional. |
| `POST /tracks/{track_id}/playback` | Obter autorização/URL curta para streaming da faixa autorizada. |

### Uploads e assets

| Método e rota | Finalidade |
|---|---|
| `POST /uploads` | Criar upload para `audio` ou `cover`, declarar MIME, tamanho e checksum; retorna `upload_id` e instruções de envio. |
| `PUT` na URL retornada | Enviar bytes ao armazenamento, com suporte a partes quando configurado. |
| `POST /uploads/{upload_id}/complete` | Confirmar checksum e concluir; inicia validação/processamento. |
| `GET /uploads/{upload_id}` | Consultar estado do upload/processamento. |
| `DELETE /uploads/{upload_id}` | Cancelar upload temporário. |

A API valida ownership do upload, MIME real, tamanho, checksum e vínculo do asset ao recurso. URLs assinadas expiram e não substituem autorização dos metadados.

### Playlists

| Método e rota | Finalidade |
|---|---|
| `GET /playlists` | Listar playlists públicas, próprias e familiares autorizadas; filtros/cursor. |
| `POST /playlists` | Criar playlist com nome e escopo. |
| `GET /playlists/{playlist_id}` | Obter playlist autorizada e itens paginados/ordenados. |
| `PATCH /playlists/{playlist_id}` | Alterar nome, descrição ou escopo com controle de versão. |
| `DELETE /playlists/{playlist_id}` | Excluir playlist própria ou administrativa. |
| `POST /playlists/{playlist_id}/items` | Adicionar faixa acessível e compatível com escopo. |
| `PATCH /playlists/{playlist_id}/items/{item_id}` | Mover item para `position` solicitada. |
| `DELETE /playlists/{playlist_id}/items/{item_id}` | Remover item. |
| `POST /playlists/{playlist_id}/save` | Salvar cópia/referência na biblioteca do usuário. |
| `DELETE /playlists/{playlist_id}/save` | Remover dos salvos sem excluir a playlist original. |
| `POST /playlists/{playlist_id}/share` | Criar ou renovar link de compartilhamento conforme política aprovada. |

### Famílias

| Método e rota | Finalidade |
|---|---|
| `POST /families` | Criar família; criador ocupa uma das cinco vagas. |
| `GET /families/{family_id}` | Consultar família se membro ou admin autorizado. |
| `PATCH /families/{family_id}` | Alterar nome/configurações permitidas ao proprietário. |
| `DELETE /families/{family_id}` | Excluir família conforme política de conteúdo definida. |
| `GET /families/{family_id}/members` | Listar membros. |
| `POST /families/{family_id}/invites` | Criar convite com expiração e uso limitado. |
| `POST /family-invites/{token}/accept` | Aceitar convite se houver vaga e elegibilidade. |
| `DELETE /families/{family_id}/members/{user_id}` | Proprietário remove membro; membro pode sair por endpoint próprio. |
| `POST /families/{family_id}/leave` | Membro sai da família. |

Criação/aceite de convite deve ser transacional: concorrência não pode ultrapassar o limite de cinco membros.

### Biblioteca offline e sync incremental

| Método e rota | Finalidade |
|---|---|
| `GET /sync/changes?cursor={cursor}&limit={n}` | Retornar mudanças autorizadas desde o cursor, tombstones e novo cursor opaco. |
| `POST /sync/mutations` | Enviar lote de mutations locais idempotentes; cada resultado informa sucesso, conflito ou erro de autorização. |
| `POST /tracks/{track_id}/offline-download` | Solicitar autorização/URL de download temporária de faixa elegível. |
| `POST /offline-downloads/{id}/complete` | Confirmar download e registrar versão do recurso/entitlement baixado. |
| `GET /me/offline-downloads` | Listar downloads registrados pelo dispositivo atual. |
| `DELETE /me/offline-downloads/{id}` | Revogar/remover registro de download. |

Formato de mutation:

```json
{
  "device_id": "opaque-device-id",
  "mutations": [
    {
      "mutation_id": "uuid",
      "entity_type": "playlist_item",
      "operation": "move",
      "entity_id": "uuid",
      "base_version": 7,
      "payload": { "playlist_id": "uuid", "position": 3 }
    }
  ]
}
```

Resposta de sync distingue `applied`, `conflict`, `forbidden`, `validation_error` e `already_applied`. O cursor é opaco e vinculado ao usuário; reset/rebootstrap tem endpoint ou resposta documentada quando cursor expira.

### Administração

| Método e rota | Finalidade |
|---|---|
| `GET /admin/users` | Buscar e paginar usuários. |
| `PATCH /admin/users/{user_id}/status` | Suspender ou reativar conta com motivo. |
| `GET /admin/reports` | Listar denúncias. |
| `PATCH /admin/reports/{report_id}` | Resolver denúncia e registrar decisão. |
| `PATCH /admin/tracks/{track_id}/moderation` | Publicar, rejeitar, restringir ou remover faixa com motivo. |
| `GET /admin/audit-log` | Consultar trilha de auditoria com filtros/paginação. |

## 5. Códigos HTTP

- `200` leitura/alteração concluída; `201` recurso criado; `202` processamento assíncrono iniciado; `204` remoção concluída.
- `400` request inválido; `401` sem sessão válida; `403` papel insuficiente; `404` inexistente ou não visível; `409` conflito de versão/capacidade/estado; `413` arquivo acima do limite; `415` formato não aceito; `422` validação semântica; `429` limite de requisições; `5xx` falha do servidor.

## 6. Regras e invariantes

1. Cada endpoint confere o escopo antes de retornar metadados, playback URL ou download URL.
2. Usuário só altera/exclui conteúdo próprio, salvo administração auditada; membros só alteram conteúdo familiar conforme política.
3. Playlists não podem referenciar faixa fora do alcance de audiência da playlist.
4. Repetir uma mutation com o mesmo `mutation_id` não cria efeito duplicado.
5. Upload incompleto não aparece como faixa reproduzível.
6. Remoção, mudança de escopo, suspensão e saída de família geram alterações/tombstones para sync.
7. O endpoint público nunca inclui faixas familiares por padrão.

## 7. Questões para fechar antes da implementação

- Confirmar significado de “DeltaQ” e se existe protocolo/fornecedor específico.
- Escolher mecanismo de autenticação, banco, storage, processamento de áudio e hospedagem.
- Definir contratos finais de upload retomável, codecs, limites, streaming e cache offline.
- Definir acesso anônimo ao catálogo e compartilhamento de links.
- Definir tratamento de direitos autorais, denúncia, retenção e exclusão de conteúdo/contas.
- Confirmar cardinalidade de famílias e política de conflito para edições concorrentes.
