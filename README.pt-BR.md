# Guia de História e Patrimônio Urbano · ARA 6084

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6084/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6084/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de História e Patrimônio Urbano logo">

**Guia de estilos arquitetônicos das ruas.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de estilos arquitetônicos das ruas. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Leia a fachada em camadas: telhado, janelas, ornamentos e o térreo, que mais mudou.
- Estilos se misturam e se imitam; marque os casos incertos como incertos.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Captura de tela](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60840> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Estilos das ruas a identificar** = `45.0`
- **Já identificados** = `18.0`
- **Identificados por passeio** = `3.0`
- **Passeios planejados** = `7.0`

Saídas:

- **Falta identificar**: `27.0`
- **Necessário por passeio**: `3.86`
- **Projeção de identificados**: `39.0`
- **Progresso até aqui (%)**: `40.0`

```console
$ ./bin/ara6084 demo
Urban History & Heritage Guide
{"agent": "ara6084", "name": "Urban History & Heritage Guide", "inputs": [45.0, 18.0, 3.0, 7.0], "result": [27.0, 3.86, 39.0, 40.0]}
$ ./bin/ara6084 calculate 45.0 18.0 3.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6084","port":60840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só a `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes fixam os três nos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Respeite o patrimônio, as regras locais e as autorizações; em multidão ou emergência, siga as autoridades locais e ligue para os serviços de emergência. Estilos se misturam e se imitam; marque os casos incertos como incertos.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
