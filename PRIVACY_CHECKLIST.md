# Checklist de Privacidade para GitHub

Use esta lista antes de publicar o repositorio:

1. Verifique se os dados locais NAO serao enviados:
   - Pasta `dataset/`
   - Pasta `artifacts/`
   - Pasta `captures/`
   - Arquivos `.env`

2. Rode no terminal dentro da pasta do projeto:

```bash
git status
```

3. Se aparecer foto, video, modelo treinado ou dados pessoais, remova do stage:

```bash
git restore --staged <arquivo>
```

4. Confira os arquivos que serao versionados:

```bash
git add .
git status
```

5. Garanta que somente codigo e docs estao no commit.

## Recomendacao adicional

- Nunca publique imagens reais de pessoas sem consentimento.
- Se precisar demonstrar, use apenas amostras anonimizadas e autorizadas.
- Para entrega academica, prefira publicar so o pipeline e instrucoes de reproducao.
