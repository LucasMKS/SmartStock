# SmartStock

Controle de estoque com leitura de código de barras. Se o produto já existe, a leitura abre a consulta. Se é novo, o código vai direto para o cadastro.

[Ver a demonstração no YouTube](https://youtu.be/pfUC81NcQYs)

## Um exemplo de saída

Na primeira inicialização, o [script do MongoDB](backend/docker/init-mongo.js) cria o **Produto Teste** com o código `7891234567890` e 10 unidades.

1. Procure esse código na tela de produtos.
2. Registre a saída de 3 unidades com o motivo `Venda`. O saldo passa para 7.
3. Confira a movimentação no histórico. Tente retirar mais 8 unidades. O sistema deve recusar a saída e manter o saldo em 7.

A regra está em [RemoverEstoqueUseCase](backend/src/main/java/com/lucasmks/domain/usecase/RemoverEstoqueUseCase.java). O [teste de estoque insuficiente](backend/src/test/java/com/lucasmks/RemoverEstoqueUseCaseTest.java) exercita essa regra sem passar pela interface.

## Como rodar

Use JDK 21, Maven, Docker com Compose, Node.js 22 e npm.

```sh
git clone https://github.com/LucasMKS/SmartStock.git
cd SmartStock/backend
docker compose up -d
```

O Compose sobe apenas o MongoDB, na porta `27017`. Os dados de exemplo são inseridos quando o volume está vazio. As credenciais do Compose são para desenvolvimento local.

Quando o banco estiver pronto, inicie a API Java na mesma pasta.

```sh
mvn compile exec:java "-Dexec.mainClass=com.lucasmks.ApiApplication"
```

Confira a [saúde da API](http://localhost:4567/api/health) e consulte o [produto de exemplo](http://localhost:4567/api/produtos/7891234567890).

Em outro terminal, a partir da raiz do repositório, entre em `frontend` e crie o arquivo `.env.local` com esta linha. O sufixo `/api` faz parte do endereço.

```dotenv
NEXT_PUBLIC_API_BASE_URL=http://localhost:4567/api
```

```sh
cd frontend
npm install
npm run dev
```

Abra [localhost:3000](http://localhost:3000). Se alterar o arquivo de ambiente, reinicie o servidor do Next.js.

## Onde o código fica

- A [leitura do código de barras](frontend/src/hooks/useGlobalBarcodeScanner.ts) fica na interface em Next.js e TypeScript.
- A [API em Spark Java](backend/src/main/java/com/lucasmks/api/controller) recebe as requisições de produtos, histórico e painel.
- Os [casos de uso](backend/src/main/java/com/lucasmks/domain/usecase) dependem de interfaces de repositório. A [persistência em MongoDB](backend/src/main/java/com/lucasmks/infrastructure/persistence) fica separada dessas regras.

Para rodar os testes, execute `mvn test` em `backend`. Para parar o banco, use `docker compose down` na mesma pasta.

[Licença MIT](LICENSE)
