# Build e publicação no VS Code Marketplace

Guia rápido para gerar o `.vsix` e publicar uma nova versão do DiffSpark.

- Publisher: `thiagopsnfg`
- Página: <https://marketplace.visualstudio.com/items?itemName=thiagopsnfg.diffspark>
- Gerenciar publisher: <https://marketplace.visualstudio.com/manage/publishers/thiagopsnfg>

## 1. Pré-requisitos (uma vez só)

```bash
npm install -g @vscode/vsce   # CLI de empacotamento/publicação
npm ci                        # dependências do projeto
```

### Personal Access Token (PAT)

O `vsce` autentica no Marketplace com um PAT do Azure DevOps.

1. Acesse <https://dev.azure.com> → ícone de usuário → **Personal access tokens** → **New Token**.
2. **Organization:** `All accessible organizations`.
3. **Scopes:** `Custom defined` → **Show all scopes** → **Marketplace** → marque **Manage**.
4. Defina a validade (máx. 1 ano) e copie o token.
5. Faça login:

   ```bash
   vsce login thiagopsnfg   # cola o PAT quando pedir
   ```

> Erro `401`/`403` ou "Access Denied" ao publicar quase sempre significa PAT expirado
> ou criado sem "All accessible organizations". Gere outro e rode `vsce login` de novo.

## 2. Checklist antes de publicar

```bash
git checkout main && git pull
npm run check     # lint/format (Biome)
npm test          # compila e roda os testes
```

- Atualize o [CHANGELOG.md](CHANGELOG.md): mova os itens de `## [Unreleased]` para
  `## [x.y.z] - AAAA-MM-DD` com a nova versão.
- Se mudou algo visível, confira o [README.md](README.md) e as imagens em `images/`.
- Commit das mudanças de changelog/README antes do próximo passo (o `npm version` exige working tree limpa).

## 3. Versionar

Use SemVer. O `npm version` atualiza `package.json` + `package-lock.json`, cria o commit `x.y.z` e a tag `vx.y.z`:

```bash
npm version patch   # 0.1.4 -> 0.1.5 (correções)
npm version minor   # 0.1.4 -> 0.2.0 (features)
npm version major   # 0.1.4 -> 1.0.0 (breaking)
```

## 4. Build e teste local do pacote

```bash
vsce package        # roda "vscode:prepublish" (tsc) e gera diffspark-x.y.z.vsix
vsce ls             # lista os arquivos que vão dentro do pacote
```

O que entra/sai do pacote é controlado pelo [.vscodeignore](.vscodeignore).

Instale o `.vsix` localmente e teste antes de publicar:

```bash
code --install-extension diffspark-x.y.z.vsix --force
```

(ou: Extensions → `...` → **Install from VSIX...**). Recarregue a janela e valide os fluxos principais.

## 5. Publicar

Publicar o `.vsix` já testado:

```bash
vsce publish --packagePath diffspark-x.y.z.vsix
```

Ou empacotar e publicar direto (pulando o passo 4):

```bash
vsce publish
```

> Alternativa sem `npm version`: `vsce publish patch|minor|major` incrementa a versão,
> cria commit/tag e publica de uma vez.

A nova versão leva alguns minutos para aparecer no Marketplace e no VS Code.

## 6. Pós-publicação

```bash
git push && git push --tags
```

- Confira a página do Marketplace (versão, README, changelog).
- Opcional: crie uma release no GitHub a partir da tag `vx.y.z` anexando o `.vsix`.
- Remova `.vsix` antigos da raiz (estão no `.gitignore`, mas acumulam).

## Problemas comuns

| Sintoma | Solução |
| --- | --- |
| `401`/`403`, "Access Denied" | PAT expirado/escopo errado → gerar novo PAT e `vsce login thiagopsnfg`. |
| "version already exists" | A versão já foi publicada → `npm version patch` e publicar de novo. |
| Extensão não ativa após instalar | Verifique se `dist/` está no pacote (`vsce ls`) e se `npm run compile` não deu erro. |
| Pacote grande/arquivos indesejados | Ajustar o [.vscodeignore](.vscodeignore) e conferir com `vsce ls`. |
| Imagens quebradas no Marketplace | Use URLs absolutas (`https://...`) ou garanta que `repository` no `package.json` esteja correto. |

## Despublicar / remover versão

Não é possível apagar uma versão específica pelo CLI; publique uma versão nova com a correção.
Para remover a extensão inteira (cuidado!): `vsce unpublish thiagopsnfg.diffspark`.
