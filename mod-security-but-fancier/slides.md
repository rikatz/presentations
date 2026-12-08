<!-- .slide: class="title center" data-background-color="#ee0000" -->

# mod_security, but fancier

### Como estamos trazendo um WAF para o OpenShift

<p class="muted">Ricardo Katz · Engineer @ WAF & AI Gateway team · Dezembro 2026</p>

Note:
- Público: engenheiros de outras áreas (kernel, Ansible...). Ninguém precisa saber o que é um WAF.
- Roteiro: o que é um WAF; a história em três motores (ModSecurity, Coraza, coraza-rs) e as lições do port para Rust; o que o Praxis tem a ver com isso; e onde roda no OpenShift hoje.
- 30 minutos: os slides verticais (para baixo) são aprofundamento; pule se faltar tempo.
- A integração com Istio e com o cluster-ingress-operator fica para outra apresentação.
- Todo número tem fonte nestas notas. Planos aparecem como direção, sem datas.

---

## A caixa cara que todo mundo desliga

1. Compra o appliance de WAF
2. Liga em modo de **bloqueio**
3. Primeiro falso positivo em produção
4. Desliga, ou deixa só **registrando**

Note:
- Este é o padrão que vemos em conversas com clientes, não um dado medido: não há número nem fonte publicada para isso, por isso o slide não tem números.
- O ponto: o problema não é só ter um WAF, é conseguir operar um WAF. As regras precisam ser ajustadas por aplicação, versionadas e testadas, como qualquer outra configuração.
- É isso que tentamos resolver: WAF como parte da plataforma (regras como recursos do Kubernetes), não como uma caixa à parte.

---

<!-- .slide: class="divider center" -->

<p class="marker">Parte 1</p>

## WAF em 1 minuto

Note:
Para quem nunca operou um WAF: o que ele faz e como é uma regra.

---

## O que é um WAF

### Um filtro HTTP que lê a requisição antes da aplicação

<div class="flow">
  <div>Cliente<small><code>GET /produtos?id=7</code></small></div>
  <div>WAF<small>nada suspeito</small></div>
  <div>Aplicação</div>
</div>

<div class="flow">
  <div class="fragment">Atacante<small><code>id=1' OR '1'='1</code></small></div>
  <div class="accent fragment">WAF<small>regra 942100: SQL injection</small></div>
  <div class="accent fragment"><code>403</code><small>a aplicação nunca vê</small></div>
</div>

Note:
- Primeira linha: requisição normal, passa. Segunda linha (passo a passo): uma SQL injection clássica no parâmetro id, detectada e bloqueada antes de chegar na aplicação.
- WAF = Web Application Firewall. Diferente de um firewall de rede (IP/porta), ele lê o HTTP: URL, headers, cookies, corpo.
- O payload `1' OR '1'='1` é o exemplo do README do libperfusion (coraza-rs, libperfusion/README.md:10), que o detecta como SQLi.
- 942100 é a regra do CRS que usa o detector de SQLi (CRS v4.31.0, REQUEST-942-APPLICATION-ATTACK-SQLI.conf:46). No CRS a ação é `block`: a decisão final vem da pontuação de anomalia, mas o efeito aqui é o mesmo.
- O status 403 é o padrão de bloqueio; é configurável.

--

## Como é uma regra

```apache
SecRule ARGS|REQUEST_COOKIES|REQUEST_HEADERS:User-Agent "@detectSQLi" \
    "id:942100,phase:2,block,t:urlDecodeUni,\
    msg:'SQL Injection Attack Detected via libinjection'"
```

- **Onde olhar**, **o que testar**, **o que fazer**
- A linguagem é **SecLang**, de 2002
- O **CRS** (OWASP Core Rule Set): centenas de regras prontas

Note:
- Regra simplificada a partir da 942100 real (CRS v4.31.0, envoy-coraza/crs/rules/REQUEST-942-APPLICATION-ATTACK-SQLI.conf, linhas 46–58). A real lê mais variáveis (cookies e seus nomes, User-Agent, Referer, nomes e valores de argumentos, XML) e aplica as transformações t:none, t:utf8toUnicode, t:urlDecodeUni, t:removeNulls.
- Estrutura: variáveis (onde olhar), operador (o que testar; aqui @detectSQLi, a libinjection), ações (id, fase, block, transformações, mensagem).
- CRS: "a set of generic attack detection rules for use with OWASP ModSecurity, OWASP Coraza, or other compatible web application firewalls", projeto OWASP Flagship (coreruleset-4.30.0/README.md).
- Tamanho: o go-ftw do coraza-rs conta 681 regras e 5.334 testes no CRS v4.31.0 (ftw-runner/testdata/crs/README.md).
- O CRS tem níveis de paranoia (paranoia-level/1 a 4): mais alto pega mais ataques e gera mais falsos positivos. A 942100 é PL1.
- Não entrar em detalhes de SecLang: só mostrar a cara.

---

<!-- .slide: class="divider center" -->

<p class="marker">Parte 2</p>

## Três motores, um idioma

### ModSecurity → Coraza → coraza-rs

Note:
A mesma linguagem de regras (SecLang) e o mesmo CRS atravessam os três motores. O que muda é onde o motor roda.

---

## Anos 2000: Apache + mod_security

| Ano | O quê |
| --- | --- |
| 2002 | Ivan Ristić lança o ModSecurity, um módulo do **Apache httpd** |
| 2010 | A Trustwave compra a Breach Security; licença Apache |
| 2018 | ModSecurity v3 (`libmodsecurity`): sai de dentro do Apache |
| 2024 | O projeto vai para a **OWASP**; acaba o suporte comercial |

Note:
- 2002: primeira versão em novembro de 2002, para o Apache 1.3 (Wikipedia, "ModSecurity").
- 2010: a Trustwave comprou a Breach Security em junho de 2010 e relicenciou o ModSecurity sob a Apache License (Wikipedia).
- 2018: libmodsecurity (ModSecurity 3.0) apresentado publicamente em 2018 (Wikipedia).
- 2024: a Trustwave transferiu o repositório para a OWASP em 2024-01-25 (owasp.org/www-project-modsecurity, linha do tempo de CVEs; anúncio no blog do CRS em 2024-01-15). Fim do suporte comercial da Trustwave em 2024-07-01, depois do fim de vendas em 2021-08-01 (blog SpiderLabs/LevelBlue, "Fare thee well ModSecurity").
- A piada do título: a ideia tem mais de 20 anos e continua útil; o que envelheceu é o modelo de "módulo dentro do servidor web".

--

## Anos 2000? O PHP também

<p class="big">67,7 %</p>

<p class="muted">dos sites cuja linguagem no servidor é conhecida usam PHP (W3Techs, dezembro de 2026)</p>

- Outubro de 2026: **php2shell**, corrupção de memória no tratamento de requisições
- Novembro: mais **7 CVEs**, 6 críticos na avaliação da Red Hat
- Do **RHEL 7 ao 10**, e o que usa pacotes do RHEL

Note:
- A piada: mod_security é tão anos 2000... quanto o PHP. E o PHP continua em toda parte, e continua recebendo CVE crítico. Coisa dos anos 2000 também é infraestrutura crítica.
- 67,7 %: W3Techs, "PHP is used by 67.7% of all the websites whose server-side programming language we know" (w3techs.com/technologies/details/pl-php, consultado em 2026-12-08). Um site pode usar mais de uma linguagem; a versão 8 é 70,8 % desses sites, a 7 é 22,3 %, a 5 é 6,8 %.
- php2shell: Red Hat RHSB-2026-013, "Request handling memory corruption - php (CVE-2026-109618, CVE-2026-109619, CVE-2026-115560)", publicado em 2026-10-21, impacto Important; RHEL 10, 9, 8 e 7 (no RHEL 7 só a CVE-2026-109619). PHP 8.5.12, 8.4.27, 8.3.36 e 8.2.35 corrigiram as duas primeiras (php.net, 2026-10-21).
- Novembro: Red Hat RHSB-2026-020, "Multiple vulnerabilities - PHP", publicado em 2026-11-19, impacto Critical: 7 CVEs, 6 Critical e 1 Important (CVE-2026-129481). PHP 8.5.13, 8.4.28, 8.3.37 e 8.2.36, anunciados no php.net como "a security release" ("The highest severity is CRITICAL").
- Afetados, segundo os bulletins: RHEL 10, 9, 8 e 7, containers baseados em RHEL e produtos que usam os canais do RHEL, como o OpenShift Container Platform.

--

## Entre o CVE e o patch, uma SecRule

```apache
# php2shell: o gatilho é um campo PHP_SESSION_UPLOAD_PROGRESS
SecRule ARGS_NAMES "@streq PHP_SESSION_UPLOAD_PROGRESS" \
    "id:1026109618,phase:2,t:none,deny,status:403,log"
```

- Testada no `coraza-rs`: **403** no gatilho, upload normal passa
- No OpenShift, vira um `RuleSource` aplicado ao Gateway, **sem reiniciar nada**
- É um **paliativo** enquanto o patch não chega, não o patch

<p class="muted">A mesma regra está no PoC público <code>eness/php2shell</code> e nos guias da Zest Security e da GetPageSpeed</p>

Note:
- O pitch: o PHP está em toda parte, o CVE sai antes de o patch chegar em todo lugar, e um WAF na plataforma deixa aplicar uma regra no mesmo dia, para todas as aplicações atrás do Gateway. É isso que queremos oferecer no OpenShift.
- Por que esse campo: o PHP2Shell chega ao callback de session.upload_progress por um campo multipart chamado PHP_SESSION_UPLOAD_PROGRESS. Bloquear o nome do campo corta esse caminho.
- Regra: apache/modsecurity-php2shell.conf do github.com/eness/php2shell-CVE-2026-109618-CVE-2026-109619-PoC (o repositório não declara licença), baixada em 2026-12-08. No slide, sem o msg. A mesma regra, com outro id, está no guia da Zest Security (id 1096180, "tested" com ModSecurity/Coraza) e, como @rx (?i)^PHP_SESSION_UPLOAD_PROGRESS$, no da GetPageSpeed (id 1000100).
- Teste (2026-12-08): coraza-rs main @ 85dd60b, RECOMMENDED_CONF + SecRuleEngine On + o arquivo do eness, sem mudanças. Resultado: campo PHP_SESSION_UPLOAD_PROGRESS em multipart → 403 pela 1026109618; o mesmo com name sem aspas → 403; o mesmo em urlencoded → 403; upload normal → passa. As regras da Zest e da GetPageSpeed deram o mesmo resultado; os extras delas também funcionaram (Zest 1096181, filename acima de 1023 bytes → 403; GetPageSpeed 1000101, nome de campo acima de 1024 bytes → 403). A 1000102 (byte NUL) não foi testada.
- Se o php.ini mudou session.upload_progress.name, o nome na regra tem que mudar junto (nota do próprio arquivo do eness).
- Por que não a regra do ikow/php2shell-poc: a regra dele para esse campo (9900100) procura em REQUEST_BODY, que o Coraza (Go e Rust) só preenche para urlencoded e raw, então não dispara em multipart; e o arquivo não carrega como está, por usar severity:'HIGH', que não existe em SecLang.
- RuleSource e aplicação sem restart: CRDs do Coraza Kubernetes Operator, entregues ao Envoy por ECDS (Parte 4).
- Limites, ditos pelos próprios guias: Zest, "Do not rely on any WAF alone" e "Attackers bypass WAFs by sending bodies the WAF and PHP read differently"; GetPageSpeed, "Edge rules are not a patch". Regras por nome de campo não cobrem todos os caminhos da CVE-2026-109618 e da CVE-2026-109619. Nenhuma fonte diz que essas regras cobrem os 7 CVEs de novembro.

---

## Coraza: o mesmo SecLang, em Go

- Projeto **OWASP**, desde 2020
- **100% compatível** com o CRS v4
- Uma **biblioteca**: plugin do Caddy, middleware em Go
- No Envoy: `coraza-proxy-wasm`, um módulo **Wasm**

Note:
- Primeiro commit: 51039d9a, 2020-05-27, Juan Pablo Tosso, "first commit" (corazawaf/coraza).
- README do upstream (coraza-upstream @ 877524f9): "written in Go, supports ModSecurity SecLang rulesets and is 100% compatible with the OWASP Core Rule Set v4"; selo "OWASP Production Project". Compatibilidade com o motor ModSecurity é "partial" (README, linha 25).
- "Coraza is a library at its core" (README:29); integrações listadas: plugin do Caddy, extensão proxy-wasm, libcoraza (C, experimental) (README:39-46).
- Wasm = WebAssembly: o Envoy carrega um binário portátil numa VM, isolado do processo. É o jeito padrão de estender o Envoy sem recompilá-lo.
- Envoy é o proxy por trás do Istio e do OpenShift Gateway API; aqui basta saber que é o proxy.

--

## O limite do Wasm em Go

- O build Wasm em Go depende do **TinyGo**, e isso fixa a versão do Go
- Nossos forks existiam só para **manter essa compatibilidade**
- Um vazamento de memória **específico do build TinyGo**

Note:
- coraza-proxy-wasm/README.md: requer TinyGo 0.34.0, "higher versions are currently not supported".
- ONBOARDING.md (diretório do time, linha 68): os forks de coraza e libinjection existem e a "only change is about downgrading Go version to keep compatibility with TinyGo (required for WASM compilation)". Requisitos internos pedem versões atuais do Go.
- Vazamento: coraza-proxy-wasm, branch fix-memory-leak @ e4332268, MEMORY_LEAK_INVESTIGATION.md: o pool de transações específico do TinyGo guarda valores num slice sem operação de purge, então corpos grandes ficam na memória. O documento chama isso de "primary theory".
- Mesmo documento: nottinygc está arquivado; o SDK oficial exigiria Go 1.24+ com wasip1 e Envoy 1.33+, ou seja, outra migração.

---

## coraza-rs: por que Rust

- O **Praxis**, nosso proxy, é escrito em Rust: um dos **principais motivos**
- Um código só, compilado para **Wasm** e para **módulo nativo** do Envoy
- Já **esperávamos ganho de desempenho**

<p class="muted">~115 mil linhas de Rust · 411 commits desde julho de 2026</p>

Note:
- O TinyGo e o vazamento de memória, no slide anterior, foram o empurrão para mudar o build Wasm; este slide é sobre por que o destino foi Rust.
- Não é uma crítica ao Coraza: é um limite do caminho Go → Wasm. O Go Coraza continua sendo a referência do port.
- O Praxis aparece na Parte 3: um engine em Rust pode virar um filtro nativo dele, sem FFI nem Wasm.
- Wasm e nativo: o envoy-coraza compila para wasm32-wasip1; o módulo nativo do Envoy (dynamic module) está em branch, na Parte 4.
- Desempenho: era uma expectativa antes do port, não uma medição; os números que a confirmam vêm nos próximos slides ("O que o Rust trouxe: desempenho" e "Wasm vs nativo").
- Números: coraza-rs main @ 85dd60b (2026-12-03), tag v0.0.3-rc.4. Linhas de Rust rastreadas no git, com testes: coraza 82.676; envoy-coraza 13.916; libperfusion 10.366; xtask 5.064; envoy-libperfusion 3.106. 411 commits desde 2026-07-20.
- É um port baseado no Coraza, não o projeto upstream em Go; atribuição e licença Apache-2.0 mantidas (docs/coraza-import-history.md). O port do engine foi escrito por Alex Snaps e depois integrado pelo time.

--

## Escrito por agentes de AI

| | Quem |
| --- | --- |
| **O que** converter | Nós |
| **Por que** converter | Nós |
| **Como**: escrever o código | Agentes de AI |
| **Revisão** | Agentes de AI |
| **Última revisão**, aprovação e merge | Um humano |

<p class="muted">Se a revisão encontra problemas, volta para a implementação</p>

Note:
- Escolhemos o escopo e os motivos; a conversão do código foi feita por agentes de AI.
- Depois que os agentes aprovam, um humano faz a última revisão, aprova e faz o merge manualmente: nada entra no main sem isso. A maior parte da revisão linha a linha é feita por loops de agentes separados, cada um com contexto limpo, checando corretude, segurança e desempenho, repetidos até aprovarem. Correções passadas levaram de 2 a 9 rodadas; os revisores acharam bypasses que a implementação não viu.
- Além da revisão, a confiança vem dos gates: go-ftw com o CRS, replays de perfis do Go, comparação diferencial com libinjection C e Go, fuzzing, gate de cobertura e benchmarks pareados.
- Fontes: deck coraza-rs-owasp (mesmo repositório), coraza-rs AGENTS.md.

--

## Guardrails

- Sem `unsafe`, sem `panic`, sem `unwrap`
- Checagem de overflow ligada em release
- ≥ 90 % de cobertura de linhas
- 10 alvos de fuzzing

Note:
- Lints negados no Cargo.toml do workspace: unsafe_code, unwrap_used, expect_used, panic, indexing_slicing ("a WAF engine must not panic on attacker-controlled input").
- overflow-checks = true no profile de release, e um teste falha se for desligado.
- Cobertura: linhas >= 90 %, regiões >= 80 %. Fuzzing: 7 alvos no coraza, 3 no libperfusion.
- Cadeia de suprimentos: cargo audit, cargo deny, Actions fixadas por SHA, commits assinados. Fonte: coraza-rs docs/ci.md @ 85dd60b.

--

## Como o código está organizado

<div class="flow">
  <div><code>libperfusion</code><small>SQLi / XSS · só depende de <code>memchr</code></small></div>
  <div class="accent back"><code>coraza</code><small>o motor SecLang</small></div>
  <div class="back"><code>envoy-coraza</code><small>filtro do Envoy · Wasm</small></div>
</div>

<p class="muted">A seta aponta para a dependência</p>

- **45 crates** no build Wasm, de 189 no `Cargo.lock`
- O que é perigoso fica **atrás de feature**: executar programa, DNS, JSON Schema
- Sem a feature, a regra é **recusada ao carregar**, nunca ignorada

Note:
- Workspace (Cargo.toml @ 85dd60b): coraza, libperfusion, envoy-coraza, envoy-libperfusion, xtask; edition 2024, rust-version 1.99. coraza depende de libperfusion; envoy-coraza depende de coraza. envoy-coraza, envoy-libperfusion e xtask são publish = false.
- libperfusion: única dependência em runtime é memchr; "does not use regular expressions or allocate while detecting" (libperfusion/README.md).
- coraza: ~65 mil linhas em 15 módulos; os maiores são transaction (~16,8 mil), body_processors (~9 mil), operators (~6,5 mil), seclang (parser winnow, ~6,4 mil). Dependências diretas: regex, aho-corasick (@pm), memchr, indexmap, ahash, winnow, ipnet, serde_json, entre outras. O parser XML é escrito à mão.
- Contagens: grep -c '^name = ' Cargo.lock = 189; cargo tree -e normal -p envoy-coraza --target wasm32-wasip1 = 45 crates únicos.
- Features do coraza (coraza/Cargo.toml:48-73): inspect-file (@inspectFile, executa um programa local), rbl (@rbl, DNS; separada de inspect-file "so an embedder can allow DNS lookups without granting process execution"), validate-schema, https-audit, fips (t:md5 / t:sha1 desligados no build). envoy-coraza usa só os defaults.
- Os crates do Envoy ficam na edition 2021: "the SDK's #[no_mangle] entry point would need unsafe syntax under edition 2024" (envoy-coraza/Cargo.toml:4).
- cargo deny: allow-list de licenças e de fontes (crates.io e o fork do SDK proxy-wasm do Kuadrant), advisories "unmaintained = all" (deny.toml).

---

## Como sabemos que está certo

### O Go Coraza é a referência

| Teste | Resultado |
| --- | ---: |
| CRS v4.31.0 com `go-ftw` | 5.312 / 5.328 |
| Suítes do Go Coraza, falhas no CRS v4.30 | 42 → 16 |
| Suíte e2e do Coraza upstream, no Envoy | 10 / 10 |
| Detector contra a `libinjection-go` | 869 casos · 17.380 campos |
| Fuzzing do parser multipart | 338 / 449 linhas |

Note:
- go-ftw é o framework de testes do CRS: manda requisições reais e confere se a regra certa disparou. CRS v4.31.0: 681 regras, 336 arquivos, 5.334 etapas. As 16 falhas são casos em que o teste do CRS espera o comportamento do Apache e o servidor segue o net/http do Go; elas estão também na lista de exceções do próprio Coraza em Go. Nenhum override aplicado. Fonte: coraza-rs ftw-runner/testdata/crs/README.md @ 85dd60b. No CRS v4.30.0: 5.215 / 5.231.
- 2bf7fd5: replay dos perfis de engine e do corpus de operadores do Go Coraza v3.8.1; no CRS v4.30, "base 42 failures, branch 16".
- PR #219 (merged): roda a suíte e2e upstream (github.com/corazawaf/coraza/v3/http/e2e) contra o envoy-coraza no Envoy, com httpbin; "10/10 upstream tests pass".
- libperfusion: oráculo libinjection-go v0.3.7; 869 casos de corpus e binários, 17.380 campos comparados, mais 770 entradas geradas; diferenças revisadas ficam num ledger (libperfusion/tests/parity/mismatch-ledger.md).
- 380027f: entradas sem quebra de linha nunca chegavam ao parser multipart; "parser went from 0/449 covered lines to 338/449".
- Revisões por agentes de AI acharam diferenças reais de paridade: captura sobreposta no @pm (d92751d, revisões DeepSeek e GLM) e uma chain entre aspas que fazia a regra sumir (879b090).
- Cada desvio do Go fica em coraza/conformance/difference-ledger.md, com o SHA-256 da entrada.

---

## O que o Rust trouxe: desempenho

<p class="big">0,66–0,89×</p>

<p class="muted">Mesmo motor, mesmas regras: tempo mediano por transação, Rust ÷ Go · o Rust é mais rápido nos 6 casos (1,13–1,52×)</p>

Note:
- get-benign 5.199 vs 5.866 ns (0,886); get-attack 5.641 vs 7.213 (0,782); form-benign 5.411 vs 7.414 (0,730); form-attack 6.001 vs 9.087 (0,660); json-benign 6.693 vs 7.785 (0,860); json-attack 7.113 vs 9.397,5 (0,757).
- Contra Go Coraza v3.8.1. Os dois motores precisam concordar no veredito antes de medir; 3.000 amostras por motor, presos a um núcleo.
- Limites: carga de 6 casos com política pequena, não o CRS; notebook (AMD Ryzen 7 PRO 7840HS) com frequência da CPU não fixada.
- O pior caso também é menor (get-benign: 86.072 ns vs 467.399 ns). O documento não sabe a causa: diz que a cauda do Go "may include garbage-collection pauses". Não afirmar que é o GC.
- Fonte: coraza-rs docs/performance.md (baseline do coordenador de 2026-10-30, revisão fa24e79).

--

## Por que ficou mais rápido

- **Detector sem alocação**: o `libperfusion` não aloca memória durante a detecção
- **Algoritmo**: buscas de substring **quadráticas** trocadas por `memchr`
- O motor inteiro? **Ainda não medimos a causa**

| SQLi no início, 1 MiB | Antes | Depois |
| --- | ---: | ---: |
| `libperfusion` | 48,0 µs | 9,1 µs |

Note:
- libperfusion é o nosso port da libinjection (o detector de SQLi/XSS por trás do @detectSQLi). "does not allocate while detecting" (libperfusion/README.md:4). É meta de desenvolvimento, não promessa de API (README:106).
- Contra libinjection-go v0.3.7: "The Go port allocates on every call (1 to 19 allocations per input). libperfusion does not allocate." SQLi ~500 → ~235 ns, XSS ~270 → ~56 ns por entrada; o próprio documento chama de "rough probe" (docs/research/libperfusion-c-binding-modsecurity.md:111-117, em branch, fora do main).
- Contra a libinjection em C (-O3): 1,8–3,6× mais rápido em todos os grupos (docs/performance.md:458).
- Tabela: otimizações P3 (docs/performance.md:433-439): 48,0–48,1 → 9,1–9,5 µs, 80–81 % mais rápido. Mecanismos citados no documento: poda de contexto, buscas com memchr, fast paths de HTML e de delimitador de SQLi (performance.md:401-403).
- Outros exemplos de algoritmo: commit 198651c troca uma busca quadrática de substring por memchr::memmem::find; commit 300f17a limita a decodificação de argumentos a O(limite) em vez de O(total).
- O que NÃO dizer: "Rust aloca menos" é falso no motor (próximo slide); o cache de transformações foi removido porque era mais lento (157,5 µs com cache vs 116,1 µs sem, performance.md:884); nenhum documento compara o regex do Rust com o do Go.
- Próximo passo, depois desta apresentação: profiling (perf no Rust, pprof no Go) para medir a causa no motor inteiro.

--

## O que o Rust trouxe: memória

<p class="big">3,2× menos</p>

<p class="muted">Pico de memória residente do processo de benchmark: 6.056 KB (Rust) vs 19.608 KB (Go)</p>

Mas o Rust faz **3–15× mais alocações**: trabalho em aberto

Note:
- Alocações por transação com CRS v4.30.0 PL1 (Rust vs Go): GET benigno 8.469 vs 2.860; GET com 50 argumentos 81.244 vs 5.525; POST urlencoded 51.494 vs 5.975; POST JSON 43.990 vs 4.891.
- Mesmo assim é mais rápido em todas as cargas medidas: "the allocation counts do not gate performance here" (docs/performance.md:792).
- A causa da diferença de memória não está documentada (o runtime e o heap do Go são suspeitos óbvios, mas não medidos).
- Fonte: coraza-rs docs/performance.md:782-792.

---

## Lição 1: compatibilidade inclui o Go

| O que a regra vê | Vem do Go, não da SecLang |
| --- | --- |
| A ordem dos argumentos | A ordem de iteração de um `map` |
| O que um regex casa | O que `\s` e `\w` significam no `regexp` |
| Os nomes dos argumentos | Uma `string` do Go guarda bytes, não só UTF-8 |
| A URL, a hora, o multipart | `net/url`, `time`, `textproto` |

<p class="muted">Compatível = reproduzir o comportamento do Go, byte a byte</p>

Note:
- O CRS foi escrito e testado contra motores que rodam sobre um runtime (ModSecurity em C, Go Coraza em Go). O que uma regra "vê" depende da SecLang e também do runtime por baixo.
- Cada linha tem um slide para baixo, com o exemplo e a fonte: ordem de iteração (issue #136), regex (pattern.rs), bytes (difference-ledger.md), biblioteca padrão (38c352f, dd0b6fb, 0623116, 9bf494c).
- Com pouco tempo, fique neste slide; as verticais são o detalhe.

--

## Ordem de iteração é semântica

```apache
# GET /s?f0=a&f1=b · a regra lê o último nome de argumento visto
SecRule ARGS_NAMES "@rx ^f[01]$" "id:1,phase:2,pass,nolog,setvar:tx.last=%{MATCHED_VAR}"
SecRule TX:last "@streq f1" "id:2,phase:2,deny,status:403,log"
```

- 40 requisições **idênticas**, vereditos diferentes nos dois motores
- Mapas com ordem aleatória: o `map` do Go e o `HashMap` do Rust
- Correção: `IndexMap`, ordem de inserção, **~2 %** de custo no JSON

Note:
- Issue #136: 40 requisições idênticas no mesmo processo; coraza-rs negou 23 e deixou passar 17, Go Coraza negou 36 e deixou passar 4. Com ARGS sem chave: 19 de 40 vs 39 de 40. As regras do slide são as do issue.
- Não havia ordem "certa" para copiar: o Go também é aleatório. O bug é o veredito mudar para a mesma requisição.
- Correção 9513151 (PR #142): Map guarda em IndexMap, ordem de inserção, como JsonArguments já fazia.
- Custo: dentro do ruído em 4 de 6 casos, ~2 % nos casos JSON (~135–140 ns por transação), aceito por ser um defeito de corretude (docs/performance.md, "Map insertion-order change").
- Para quem é de kernel: é o mesmo tipo de bug de "depende da ordem de iteração" que aparece em qualquer port.

--

## O mesmo regex, outro significado

| Padrão | Go `regexp` | Rust `regex`, ASCII |
| --- | --- | --- |
| `\s` com tab vertical (`\x0b`) | Não casa | **Casa** |
| `(?i)\w` com `ſ` ou `K` (Kelvin) | **Casa** | Não casa |

Os dois são "estilo RE2", e mesmo assim diferem: o port **reescreve as classes** antes de compilar

Note:
- coraza/src/operators/pattern.rs (função ascii_perl_classes, ~linhas 107-160): "Rust's ASCII `\s` includes vertical tab; Go's does not." e "under `(?i)` Go folds the ASCII word class to `ſ` and Kelvin sign". Commit e66a6a0 reescreveu a compilação de regex para seguir a semântica do Go.
- Outra diferença: o Go prefixa (?sm) em todo padrão; o port tira isso de propósito no !@rx negado, para ^ e $ ancorarem o valor inteiro (difference-ledger.md).
- Lição: "mesma família de engine" não quer dizer "mesma semântica".

--

## Strings do Go são bytes

`/?%ff=a&%fe=b`

| | Chaves em `ARGS_GET` |
| --- | ---: |
| Go Coraza | 2 |
| coraza-rs com `&str` | **1**: as duas viraram `U+FFFD` |
| coraza-rs hoje | 2 |

Um atacante escolhe os bytes: **guarde bytes**, não texto

Note:
- Uma string do Go é uma sequência de bytes qualquer; &str no Rust precisa ser UTF-8 válido. A conversão com perda trocava 0xff e 0xfe por U+FFFD, e as duas chaves se fundiam.
- Mesmo problema em chaves JSON, nomes de partes multipart e no alvo da requisição. Todos guardam bytes agora: 27a8973 (alvo da requisição), 8de661c, b29beb4.
- Fonte: coraza/conformance/difference-ledger.md, linhas args-get-invalid-utf8-names, json-invalid-utf8-keys, multipart-invalid-utf8-names ("Resolved end to end").

--

## A biblioteca padrão do Go é a especificação

- `net/url`: diferencial com **40.060** alvos aleatórios
- `time.Local`: leitor de fuso próprio, conferido em **456.768** horários
- `html.UnescapeString`, `textproto`, Unicode em `multİpart/form-data`

Note:
- 38c352f: o Go 1.25 divide a porta no último ":" mesmo em hosts http(s) com vários ":"; achado com "a 40,060-target randomized differential against the Go reference".
- dd0b6fb: TIME_* e logs de auditoria eram calculados em UTC; o Go formata no fuso local do processo. 0623116: o leitor TZif lê o rodapé POSIX como o time.tzset do Go, conferido "over 456,768 hourly" offsets contra time.LoadLocationFromTZData.
- 92cfc01: html.UnescapeString. 9bf494c: Content-Type e charsets dobrados com as regras Unicode do Go; um backend em Go lia `multİpart/form-data` como upload enquanto as regras viam um corpo comum. O mesmo commit conta cookies no SecArgumentsLimit: um cookie de 60 KB custava ~1 s de CPU por worker.
- Por que importa: o CRS foi escrito e testado contra o comportamento do ModSecurity e do Go Coraza. Divergir da stdlib = regra que não dispara.

---

## Lição 2: desempenho se mede, não se supõe

| | O que medimos |
| --- | --- |
| O **pior caso** | Entradas forjadas: até 20 s de CPU numa requisição, agora linear |
| As **otimizações** | Cache e `opt-level` "s" / "z" perderam; thin LTO ganhou |

<p class="muted">Nenhuma mudança de desempenho entra sem benchmark pareado, antes e depois</p>

Note:
- Os dois lados do mesmo hábito: o pior caso que ninguém imaginou (achado com entradas forjadas) e a otimização que todo mundo achava que ia ajudar (que perdeu no benchmark).
- Cada linha tem um slide para baixo com a tabela e as fontes: 3f93e82 / PR #183, PR #172, be8ee50; PR #173, Cargo.toml:252, 85dd60b.
- Gate de desempenho (coraza-rs AGENTS.md): pelo menos 3 rodadas pareadas, alternando qual árvore roda primeiro.

--

## Entradas forjadas acham o pior caso

| Caso | Antes | Depois |
| --- | ---: | ---: |
| Checagem multiphase, cookies + chain do CRS | até 20 s de CPU | linear |
| `@contains`, quase-match de 64 KiB | 56,55 ms | 268 µs |
| Log de auditoria de uma requisição de 35 KB | derrubava a VM | linear |

Note:
- 3f93e82 (PR #183): "cookies and XML values matching a CRS chain made one request cost up to 20 s of CPU under multiphase evaluation, which the connector always enables". Agora um índice por avaliação e um lookup em hash por checagem; um teste diferencial mantém o algoritmo antigo como oráculo.
- PR #172: windows().any() era quadrático; haystack de 128 KiB com macro de 64 KiB: 56,55 ms [55,78–56,91] → 268,44 µs [264,41–289,91], 210,6× mais rápido, em 3 rodadas pareadas.
- be8ee50: com as partes H e K, uma regra com muitos matches gerava saída quadrática "so a 35 KB request could trap the Wasm VM". Agora no máximo 8 pares por regra e URI cortada em 1 KiB.
- Lição: todo parser exposto à internet precisa de teste de pior caso, não só de casos comuns.

--

## Otimizações: o benchmark decide

| Ideia | Resultado | Ficou? |
| --- | --- | --- |
| Cache de prefixos | CRS: 1,92 ms com cache, 0,845 ms sem | Não |
| `opt-level` "s" / "z" | Wasm menor, de 7 % a 2× mais lento por requisição | Não |
| Thin LTO | 8–16 % menos instruções por requisição | **Sim** |

Note:
- Cache: docs/performance.md:884, "Cache prototype remains removed. Same-source ablation measured cached 157.5 µs vs uncached 116.1 µs ... 1.92 ms vs 0.845 ms for CRS execution" (PR #173).
- opt-level: comentário no Cargo.toml:252, "s"/"z" "cost 7 % to 2x per request (measured on V8)".
- Thin LTO: 85dd60b; sem LTO entre crates, as chamadas para regex-automata, aho-corasick, indexmap e libperfusion não são inlined; também 4 % menos tempo de configuração.
- Gate de desempenho (coraza-rs AGENTS.md): pelo menos 3 rodadas pareadas, alternando qual árvore roda primeiro.

---

## Lição 3: no Wasm, memória que acaba derruba a VM

- Sem memória, a VM Wasm faz **trap**
- HTTP body forjado: pico de **20–50×** na memória
- Avaliação de regras: uma requisição usava de **4 a 13×** os 64 MiB reservados para a VM
- Correção: tudo que aloca é **cobrado de um orçamento**; acabou, a requisição é recusada

Note:
- ab1bc50 (#152): XML, JSON, urlencoded e multipart cobram o custo antes de alocar; "a crafted body gets REQBODY_ERROR instead of a 20-50x peak".
- Os 64 MiB: o envoy-coraza reserva 64 MiB de memória para bodies no root context, o contexto do proxy-wasm que vive uma vez por VM, isto é, por worker do Envoy (envoy-coraza/README.md:55, MAX_ROOT_RETAINED_BODY_BYTES em envoy-coraza/src/stream.rs).
- 548f964: "rule evaluation allocated outside every budget, so one request could grow the Wasm VM to 4-13 times its 64 MiB root and trap it". Agora match records, MATCHED_VARS, escritas em TX e capturas são cobrados do orçamento; quando acaba, a avaliação para e o envoy-coraza responde 503 na requisição e 502 na resposta.
- Também: a memória linear do Wasm cresce e um worker "never gives back" (envoy-coraza/README.md:153-154).
- Num processo nativo, isso seria só pressão de memória; no Wasm, é uma parada da VM.

---

<!-- .slide: class="divider center" -->

<p class="marker">Parte 3</p>

## E o Praxis?

### Onde o Rust se paga

Note:
Aqui tudo é direção e proposta: não há código de WAF no Praxis hoje.

---

## Praxis

### Um framework em Rust para construir proxies

- Construído sobre o **Pingora**
- Tudo é **filtro**: roteamento, balanceamento, rate limit
- Qualquer filtro pode **cortar** a requisição
- Base do **Praxis AI**, o AI gateway (sim, tudo é AI agora!)

Note:
- README: "Praxis is a Rust-based framework for building proxy servers." (praxis/README.md:11, praxis @ d8253e0, 2026-11-30, versão 0.8.0).
- Pingora via um fork temporário (praxis/Cargo.toml:67-70, github.com/praxis-proxy/pingora).
- docs/architecture/overview.md, "Filter-First Design": roteamento, balanceamento e rate limit são filtros montados em pipelines por chains nomeadas; filtros de request rodam na ordem declarada, de response na ordem inversa; qualquer filtro pode fazer short-circuit. Entre os casos de uso: "Security gateway: Guardrails, network policy, identity, delegation, and authorization".
- Praxis AI: "an AI gateway built on Praxis" (ai/README.md, ai @ ba74c756).
- Projeto público: github.com/praxis-proxy.

---

## Praxis Policy Engine (PPE)

### Quem pode chamar o quê, e para onde vão os dados

- Identidade, autorização, delegação, proteção de dados, auditoria
- Linguagem própria (APL) e pontos de decisão **Cedar**, **CEL** e **OPA**
- Toda chamada passa pelas mesmas **4 fases**

<p class="muted">Embutido no Praxis como o filtro <code>policy</code></p>

Note:
- policy/README.md (policy @ 78bf7e6, 2026-10-22): "Policy engine for Praxis, covering both standard policy use cases as well as AI inference and agents... It decides who may call which tool, what data comes back, and where that data is allowed to go next."
- Capacidades: Identity, Authorization, Delegation (RFC 8693), Data control (redação, "Session Taint"), aprovação fora de banda, Audit.
- As 4 fases: "validate arguments, evaluate policy, transform the result, run post-policy checks" (policy/docs/content/overview.md:29-30).
- Integração: biblioteca Rust embutida pelo filtro policy do Praxis, não um serviço externo (praxis/docs/security/policy-enforcement.md).
- APL aparece como "Authorization Policy Language" (crate ppe-apl-core) e como "Authorization Policy Layer" (docs/content/apl/index.md); o nome ainda não é consistente.

---

## WAF no Praxis

<div class="flow">
  <div>Requisição</div>
  <div class="off">filtro <code>waf</code><small>coraza-rs, como crate</small></div>
  <div>filtro <code>policy</code><small>PPE</small></div>
  <div>Upstream</div>
</div>

- O motor vira **um filtro nativo**, sem Wasm e sem FFI
- Mesmo modelo dos filtros que já existem

<p class="muted">Ideia, não há código</p>

Note:
- Não existe WAF no Praxis nem no PPE hoje (grep em todos os repositórios do Praxis: nenhuma menção a Coraza ou ModSecurity).
- Por que é natural: filtros externos entram "the same way built-ins do: same ordering, context access, and short-circuit behavior", registrados com export_filters!, sem mudar o Praxis (praxis/docs/developing/extensions.md).
- Ganchos: on_request_head (rejeição cedo), on_request_body, on_response, on_response_body (praxis/docs/filters/README.md). Corpo: StreamBuffer com max_bytes, 413 acima do limite (docs/architecture/body-buffering.md).
- Esse é o motivo de longo prazo do port para Rust (Parte 2): o mesmo crate coraza que roda no Envoy pode rodar aqui como filtro.
- Pontilhado = proposto.

--

## O WAF sinaliza, a política decide

<div class="flow">
  <div><code>POST /login</code></div>
  <div class="off">Inspeção<small>publica um resultado</small></div>
  <div class="accent">Regra CEL no PPE<small>nega, ou deixa passar</small></div>
</div>

- Hoje a decisão de bloquear fica **dentro** do WAF
- Aqui, o WAF vira **um sinal** entre outros: identidade, rota, agente
- Bloqueio: o PPE ainda **não recebe o corpo** da requisição

<p class="muted">Proposta <code>01239</code>, decision models · status: proposed</p>

Note:
- Proposta praxis-proxy/praxis#1239, "Decision models for PPE" (enhancements/proposals/01239_decision-models.md, enhancements @ e5f85b4), status proposed. O exemplo 1 é "WAF-style inspection followed by a CEL decision": um modelo avalia o corpo de POST /login (com "' OR 1=1 --" na senha), e uma regra CEL lê o resultado e nega.
- Na proposta, quem inspeciona é um modelo de decisão, não o Coraza. Usar o coraza-rs como essa fonte de sinal é a nossa ideia, ainda não escrita.
- A proposta exige fail-closed: "WAF, injection, and PII protection examples deny on missing or failed evaluation (fail closed)."
- O bloqueio, nas palavras dela: "the current generic HTTP hook payload carries no body. HTTP dispatch alone does not enable WAF body inspection."
- Revisão da PR #33 (praxis-proxy/enhancements): o CodeRabbit marcou como "major" definir como os corpos de requisição e resposta chegam ao avaliador, já que as subchains de branch do Praxis não executam hooks de body. O araujof sugeriu um trait DecisionModelBackend no padrão PdpResolver/PdpFactory, com o kind model/decision: o mesmo encaixe serviria para um backend de WAF. A proposta também nega garantias de "WAF coverage" (non-goals): um motor determinístico como o coraza-rs seria complemento, não concorrente.
- Por que é interessante: separa detectar de decidir. A mesma detecção pode bloquear num endpoint, só registrar em outro, ou combinar com a identidade de quem chama.

---

<!-- .slide: class="divider center" -->

<p class="marker">Parte 4</p>

## No OpenShift

### Por enquanto, em uma página

Note:
Visão geral. A integração com Istio e com o cluster-ingress-operator ganha uma apresentação própria.

---

## Onde roda hoje

<div class="flow">
  <div>Cliente</div>
  <div class="accent">Gateway<small>Envoy + coraza-rs</small></div>
  <div>Aplicação</div>
</div>

<div class="flow">
  <div class="fragment">Regras<small>recursos do Kubernetes</small></div>
  <div class="fragment">Coraza Kubernetes Operator<small>valida e publica</small></div>
  <div class="fragment">Gateway<small>módulo Wasm + regras via ECDS</small></div>
</div>

<p class="muted">Gateway API no OpenShift, com Istio / OSSM · detalhes na próxima apresentação</p>

Note:
- Primeira linha: o tráfego. O WAF roda dentro do Envoy do Gateway (Gateway API, implementado pelo Istio / OpenShift Service Mesh).
- Segunda linha: o controle. As regras são recursos do Kubernetes (RuleSource, RuleData, RuleSet, Engine; API waf.k8s.coraza.io/v1alpha1). O operator valida, monta e entrega para o Envoy, sem reiniciar pods.
- ECDS = Extension Config Discovery Service do Envoy: o operator serve a configuração do filtro por gRPC, e o Envoy baixa o módulo Wasm por HTTPS conferindo o sha256. Não cria WasmPlugin. Até a configuração chegar, um Engine fail-closed nega tudo.
- Data plane: o envoy-coraza do coraza-rs (Wasm), não mais o coraza-proxy-wasm em Go.
- Hoje: só Istio + Wasm, só o Gateway de ingress; OCP 4.20+. O projeto não distribui regras: o CRS é usado nos testes.
- cluster-ingress-operator: por enquanto só observabilidade. Com uma anotação interna na GatewayClass padrão, ele configura no Istio um provider OpenTelemetry (waf-log-collector) que exporta os eventos do WAF (regra, ação, fase, severidade). Commit 6daaab20, PR #1555, mergeado em 2026-09-08.
- Fontes: coraza-kubernetes-operator upstream/main @ bff097d (README, design/002-ecds-rule-distribution.md, internal/assets/plugin.manifest.yaml); cluster-ingress-operator main @ 6744601 (pkg/operator/controller/gatewayclass/istio_sail_installer.go:301-356).

---

## Antes, hoje, próximo

<div class="flow">
  <div>Antes<small><code>coraza-proxy-wasm</code><br />Go · TinyGo · Wasm</small></div>
  <div class="accent">Hoje<small><code>envoy-coraza</code><br />Rust · Wasm</small></div>
  <div class="off">Próximo<small>dynamic module<br />Rust · nativo</small></div>
</div>

- O operator já entrega o motor em **Rust** (`v0.6.0-rc.2`)
- Próximo: o Envoy carrega o WAF como **biblioteca nativa**, sem VM

Note:
- Hoje: CKO v0.6.0-rc.2 (2026-12-03, "bump coraza-rs to v0.0.3-rc.4 and CRS to v4.31.0"). Makefile: CORAZA_RS_VERSION=85dd60b, WASM_RELEASE_VERSION=v0.0.3-rc.4. A API ainda é v1alpha1.
- Dynamic modules: extensão nativa do Envoy (envoy.filters.http.dynamic_modules), uma .so carregada no processo. No coraza-rs, em branch (envoy-coraza-dynamic, envoy-coraza-dynamic-evidence), fora do main.
- Pontilhado = ainda não entregue.

--

## Wasm vs nativo

| Envoy 1.40, CRS | Wasm | Nativo |
| --- | ---: | ---: |
| Tempo até ficar pronto | 3,30 s | 1,35 s |
| Latência p50, tráfego benigno | 18,0 ms | 14,1 ms |
| Pico de memória, benigno | 325 MiB | 123 MiB |
| Corpos grandes | 5,7 req/s | 9,9 req/s |

<p class="muted">Por quê: sem VM Wasm para subir, sem uma instância Wasm com memória própria em cada worker</p>

Note:
- Medianas, CRS fixado (4.30), Envoy 1.40.0. Fonte: coraza-rs branch envoy-coraza-dynamic-evidence @ febd6c1, docs/envoy-coraza-dynamic-stage-f.md (tabela "Selected medians").
- Envoy sem WAF, mesma carga: pronto em 1,05 s, p50 benigno 5,12 ms, 404 req/s com corpos grandes, 74 MiB. Com o CRS, os dois filtros pagam caro em corpos grandes.
- Com regras mínimas o nativo foi mais lento no p50 benigno (6,26 vs 5,63 ms). O documento: "There is no asserted speedup target."
- Por quê (documentado): "Native compilation removes WASI imports and Wasm VM setup, not SecLang compilation cost" (plano do dynamic module). No Wasm cada worker tem instância e memória próprias (docs/envoy-wasm-plan.md:97), e a memória linear do Wasm um worker "never gives back" (envoy-coraza/README.md:153-154).
- O próprio plano avisa: "This is not an end-to-end zero-copy or allocation-free WAF."

---

## Onde estamos

| | Estado |
| --- | --- |
| `coraza-rs`: o motor em Rust | Pré-1.0, CRS v4.31.0 passando |
| Operator com Istio / OSSM, Wasm | `v0.6.0-rc.2`, API `v1alpha1` |
| Logs do WAF via cluster-ingress-operator | Mergeado, por anotação interna |
| Envoy dynamic module | Em branch, medido |
| WAF no Praxis / sinal para o PPE | Ideia / proposta |

Note:
- coraza-rs: main @ 85dd60b, tag v0.0.3-rc.4; APIs públicas ainda mudam entre releases. go-ftw: 5.312 / 5.328.
- CKO: tag v0.6.0-rc.2; só Istio + Wasm, só Gateway de ingress, OCP 4.20+.
- CIO: commit 6daaab20 (PR #1555), só observabilidade; não instala o operator.
- Dynamic module: branches envoy-coraza-dynamic e envoy-coraza-dynamic-evidence do coraza-rs; números no slide "Wasm vs nativo".
- Praxis: nenhuma linha de código de WAF; proposta 01239 em status proposed.
- Sem datas: tudo que não está mergeado é direção, não compromisso.

---

<!-- .slide: class="title center" data-background-color="#151515" -->

# Obrigado

<p class="muted"><code>github.com/networking-incubator/coraza-rs</code><br /><code>github.com/networking-incubator/coraza-kubernetes-operator</code><br /><code>github.com/praxis-proxy</code></p>

Note:
- coraza-rs: o motor e o filtro do Envoy.
- coraza-kubernetes-operator: o operator.
- praxis-proxy: o Praxis, o Praxis AI e o PPE.
- Perguntas.
