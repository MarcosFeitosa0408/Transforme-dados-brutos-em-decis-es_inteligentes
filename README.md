# Transforme-dados-brutos-em-decis-es_inteligentes
Plataforma que transforma dados brutos em decisões claras e inteligentes.

## Executar localmente

Na raiz do repositório, com Python instalado, crie um ambiente virtual e instale as dependências:

```bash
python -m venv .venv
```

Ative o ambiente (`.venv\Scripts\activate` no Windows CMD ou `source .venv/bin/activate` no Linux/macOS). Em seguida:

```bash
python -m pip install -r backend/requirements.txt
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8001
```

Em outro terminal, na raiz do repositório:

```bash
python -m http.server 8080 --bind 127.0.0.1 --directory frontend
```

Abra http://127.0.0.1:8080 no navegador. O frontend utiliza a API local na porta 8001. Envie um arquivo CSV ou XLSX com dados fictícios para experimentar a análise.

## Verificações

- API: http://127.0.0.1:8001/health (resposta esperada: `{"status":"healthy"}`).
- Documentação interativa: http://127.0.0.1:8001/docs.
- Testes automatizados, na raiz e com o ambiente virtual ativo: `python -m pytest tests`.

## Limitações de publicação

O endereço da API está fixado em `frontend/script.js` para uso local. Uma publicação pública do frontend exige configurar um endereço de API apropriado e revisar as permissões CORS. O arquivo `render.yaml` está vazio; este guia não configura hospedagem nem provisiona serviços pagos.
