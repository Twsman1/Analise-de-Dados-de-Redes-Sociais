# 📊 Análise de Dados de Redes Sociais

<p align="center">
  <img src="https://img.shields.io/badge/Neo4j-Aura-008CC1?style=for-the-badge&logo=neo4j&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cypher-Query_Language-4A9F6F?style=for-the-badge&logo=neo4j&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dataset-Top_200_Instagram-E1306C?style=for-the-badge&logo=instagram&logoColor=white"/>
  <img src="https://img.shields.io/badge/Análise-Graph_Clustering-FF6B35?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Concluído-22C55E?style=for-the-badge"/>
</p>

> Modelagem e análise de dados dos **200 maiores influenciadores do Instagram** em um banco de dados de grafo (Neo4j Aura), com foco em descoberta de comunidades, padrões de engajamento e dinâmicas de mercado.

---

## 🗂️ Sobre o Dataset

| Campo | Tipo | Descrição |
|---|---|---|
| `rank` | Inteiro | Posição global do influenciador |
| `channel_info` | String | Username do Instagram |
| `influence_score` | Inteiro (0–100) | Score proprietário de influência |
| `posts` | String (ex: `3.3k`) | Total de publicações |
| `followers` | String (ex: `475.8m`) | Total de seguidores |
| `avg_likes` | String (ex: `8.7m`) | Média histórica de likes |
| `60_day_eng_rate` | String (ex: `1.39%`) | Taxa de engajamento em 60 dias |
| `new_post_avg_like` | String (ex: `6.5m`) | Média de likes nos posts recentes |
| `total_likes` | String (ex: `29.0b`) | Total acumulado de likes |
| `country` | String (nullable) | País de origem |

> ⚠️ Todos os valores numéricos chegam em formato abreviado (`k/m/b/%`) e foram normalizados para `Float` durante o import.

---

## 🔷 Modelo de Grafo

### Nós

| Label | Propriedades | Papel |
|---|---|---|
| `Influencer` | `username, rank, influence_score, followers, posts, avg_likes, total_likes, eng_rate, new_post_avg_like` | Perfil do criador de conteúdo |
| `Country` | `name` | País de origem |
| `Market` | `name, country, tier` | Hub: país + porte (ex: `Brazil · Macro`) |
| `EngagementProfile` | `name, tier, band` | Hub: comportamento de audiência (ex: `Mega · Low`) |
| `GrowthSignal` | `name` | Hub: tendência do canal (`Rising / Stable / Declining`) |

### Relacionamentos

| Relacionamento | Direção | Semântica |
|---|---|---|
| `[:FROM]` | `Influencer → Country` | País de origem |
| `[:IN_MARKET]` | `Influencer → Market` | Inserção em mercado geográfico por porte |
| `[:HAS_PROFILE]` | `Influencer → EngagementProfile` | Perfil de engajamento combinado |
| `[:HAS_GROWTH]` | `Influencer → GrowthSignal` | Sinal de crescimento do canal |

### Critérios de Classificação

**Tier** (por volume de seguidores)

| Tier | Faixa |
|---|---|
| Mega | > 100M |
| Macro | 10M – 100M |
| Mid | 1M – 10M |
| Nano | < 1M |

**Engagement Band** (taxa de engajamento em 60 dias)

| Band | Faixa |
|---|---|
| Viral | > 5% |
| High | 2% – 5% |
| Medium | 0.5% – 2% |
| Low | < 0.5% |

**Growth Signal**

| Sinal | Critério |
|---|---|
| Rising | `new_post_avg_like > avg_likes × 1.2` |
| Declining | `new_post_avg_like < avg_likes × 0.8` |
| Stable | Demais casos |

---

## ⚙️ Setup e Import

### 1. Constraints

```cypher
CREATE CONSTRAINT IF NOT EXISTS FOR (c:Country)        REQUIRE c.name IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (m:Market)         REQUIRE m.name IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (e:EngagementProfile) REQUIRE e.name IS UNIQUE;
CREATE CONSTRAINT IF NOT EXISTS FOR (g:GrowthSignal)   REQUIRE g.name IS UNIQUE;
```

### 2. Normalização das propriedades

```cypher
MATCH (n:Influencer)
WITH n,
  toFloat(replace(replace(replace(n.followers,        'm','e6'),'k','e3'),'b','e9')) AS followers,
  toFloat(replace(replace(replace(n.avg_likes,        'm','e6'),'k','e3'),'b','e9')) AS avg_likes,
  toFloat(replace(replace(replace(n.total_likes,      'm','e6'),'k','e3'),'b','e9')) AS total_likes,
  toFloat(replace(replace(replace(n.new_post_avg_like,'m','e6'),'k','e3'),'b','e9')) AS new_post_avg_like,
  toFloat(replace(replace(n.posts,'k','e3'),'m','e6'))                               AS posts,
  toFloat(replace(n.`60_day_eng_rate`,'%',''))                                        AS eng_rate
SET n.followers         = followers,
    n.avg_likes         = avg_likes,
    n.total_likes       = total_likes,
    n.new_post_avg_like = new_post_avg_like,
    n.posts             = posts,
    n.eng_rate          = eng_rate,
    n.rank              = toInteger(n.rank),
    n.influence_score   = toInteger(n.influence_score),
    n.username          = n.channel_info;
```

### 3. Nós de comunidade e relacionamentos

```cypher
// Country
MATCH (i:Influencer)
WHERE i.country IS NOT NULL AND trim(i.country) <> ''
MERGE (c:Country {name: trim(i.country)})
MERGE (i)-[:FROM]->(c);

// Market (País + Tier)
MATCH (i:Influencer)-[:FROM]->(c:Country)
WITH i, c,
  CASE
    WHEN i.followers >= 100000000 THEN 'Mega'
    WHEN i.followers >= 10000000  THEN 'Macro'
    WHEN i.followers >= 1000000   THEN 'Mid'
    ELSE 'Nano'
  END AS tier
MERGE (m:Market {name: c.name + ' · ' + tier, country: c.name, tier: tier})
MERGE (i)-[:IN_MARKET]->(m);

// EngagementProfile (Tier + Band)
MATCH (i:Influencer)
WITH i,
  CASE
    WHEN i.followers >= 100000000 THEN 'Mega'
    WHEN i.followers >= 10000000  THEN 'Macro'
    WHEN i.followers >= 1000000   THEN 'Mid'
    ELSE 'Nano'
  END AS tier,
  CASE
    WHEN i.eng_rate >= 5.0 THEN 'Viral'
    WHEN i.eng_rate >= 2.0 THEN 'High'
    WHEN i.eng_rate >= 0.5 THEN 'Medium'
    ELSE 'Low'
  END AS band
MERGE (ep:EngagementProfile {name: tier + ' · ' + band, tier: tier, band: band})
MERGE (i)-[:HAS_PROFILE]->(ep);

// GrowthSignal
MATCH (i:Influencer)
WHERE i.avg_likes > 0 AND i.new_post_avg_like > 0
WITH i,
  CASE
    WHEN i.new_post_avg_like > i.avg_likes * 1.2 THEN 'Rising'
    WHEN i.new_post_avg_like < i.avg_likes * 0.8 THEN 'Declining'
    ELSE 'Stable'
  END AS signal
MERGE (g:GrowthSignal {name: signal})
MERGE (i)-[:HAS_GROWTH]->(g);
```

---

## 🔍 Queries de Cluster

### Distribuição dos hubs de comunidade

```cypher
MATCH (m:Market)
RETURN 'Market' AS type, count(m) AS total
UNION ALL
MATCH (e:EngagementProfile)
RETURN 'EngagementProfile' AS type, count(e) AS total
UNION ALL
MATCH (g:GrowthSignal)
RETURN 'GrowthSignal' AS type, count(g) AS total;
```

### Clusters de mercado com mais membros

```cypher
MATCH (i:Influencer)-[:IN_MARKET]->(m:Market)
RETURN m.name AS market,
       count(i) AS members,
       round(avg(i.eng_rate)*100)/100 AS avg_eng,
       round(avg(i.influence_score)*10)/10 AS avg_score
ORDER BY members DESC;
```

### Cluster de engajamento mais viral

```cypher
MATCH (i:Influencer)-[:HAS_PROFILE]->(ep:EngagementProfile)
RETURN ep.name AS profile,
       count(i) AS members,
       round(avg(i.influence_score)*10)/10 AS avg_score,
       round(avg(i.eng_rate)*100)/100 AS avg_eng
ORDER BY avg_eng DESC;
```

### Rising stars por cluster de mercado

```cypher
MATCH (i:Influencer)-[:HAS_GROWTH]->(:GrowthSignal {name:'Rising'}),
      (i)-[:IN_MARKET]->(m:Market)
RETURN m.name AS market,
       collect(i.username) AS rising_influencers,
       count(i) AS total
ORDER BY total DESC;
```

### Influenciadores no cluster duplo (Market + EngagementProfile coincidentes)

```cypher
MATCH (a:Influencer)-[:IN_MARKET]->(m:Market)<-[:IN_MARKET]-(b:Influencer),
      (a)-[:HAS_PROFILE]->(ep:EngagementProfile)<-[:HAS_PROFILE]-(b)
WHERE a.username < b.username
RETURN a.username, b.username, m.name AS market, ep.name AS profile
ORDER BY market, profile;
```

### Cluster de declínio: quem está perdendo audiência?

```cypher
MATCH (i:Influencer)-[:HAS_GROWTH]->(:GrowthSignal {name:'Declining'}),
      (i)-[:IN_MARKET]->(m:Market)
RETURN m.name AS market,
       i.username,
       round(i.avg_likes/1e6*10)/10 AS hist_avg_M,
       round(i.new_post_avg_like/1e6*10)/10 AS new_avg_M,
       round((i.avg_likes - i.new_post_avg_like)/i.avg_likes*100*10)/10 AS decay_pct
ORDER BY decay_pct DESC;
```

### Anomalias: Mega influenciadores com engajamento Viral

```cypher
MATCH (i:Influencer)-[:HAS_PROFILE]->(ep:EngagementProfile)
WHERE ep.tier = 'Mega' AND ep.band = 'Viral'
RETURN i.username, i.followers, i.eng_rate, i.influence_score
ORDER BY i.eng_rate DESC;
```

---

## 💡 Aprendizados

### Modelagem de Grafos

- **Relações diretas O(n²) destroem a legibilidade.** Com 200 nós, relacionamentos como `SIMILAR_ENGAGEMENT` e `COMPETES_WITH` criavam dezenas de milhares de arestas. A solução foi substituí-los por **nós hub** — `Market`, `EngagementProfile` e `GrowthSignal` — que reduzem a densidade dramaticamente e permitem identificar clusters visualmente.

- **Nós de comunidade > arestas entre entidades.** Em vez de conectar `(A)-->(B)` quando A e B compartilham uma característica, conectar `(A)-->(HUB)<--(B)` preserva a semântica, melhora a performance das queries e deixa o grafo navegável.

- **Dados sujos exigem normalização no import.** Valores como `475.8m`, `3.3k` e `29.0b` precisaram de conversão via `replace()` encadeado antes de qualquer cálculo — uma lição sobre a importância de validar o formato dos dados antes de modelar.

### Análise de Dados

- **Followers não equivalem a influência.** O `influence_score` revelou casos onde contas com centenas de milhões de seguidores tinham scores baixos, evidenciando audiências passivas — algo que uma análise tabular convencional mascara facilmente.

- **O engajamento conta a história real.** A taxa de 60 dias foi o indicador mais revelador: influenciadores com menos seguidores mas `eng_rate` viral superam mega-contas em capacidade de mobilização real.

- **O sinal de crescimento (`GrowthSignal`) é um proxy de relevância atual.** A comparação entre `avg_likes` histórico e `new_post_avg_like` recente revelou canais em declínio que ainda mantêm ranks altos por inércia histórica.

- **Dados ausentes carregam informação.** O campo `country` nulo para vários top influenciadores não é erro — influenciadores de alcance global frequentemente não se identificam com um único país.

### Neo4j / Cypher

- **`MERGE` é idempotente — use sempre no import.** Garante que reexecutar o script não duplica dados, essencial para iteração rápida no desenvolvimento.
- **`UNION ALL` exige aliases idênticos** em todas as subqueries — armadilha comum documentada aqui.
- **A vizualização no Aura Browser é uma ferramenta de análise**, não só de apresentação: navegar pelos hubs revela padrões que queries tabulares não expõem.

---

## 🛠️ Tecnologias

<p>
  <img src="https://img.shields.io/badge/Neo4j_Aura-Cloud_Graph_DB-008CC1?style=flat-square&logo=neo4j&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cypher-Query_Language-4A9F6F?style=flat-square"/>
  <img src="https://img.shields.io/badge/CSV-Data_Import-FFD700?style=flat-square"/>
  <img src="https://img.shields.io/badge/Graph_Modeling-Community_Detection-FF6B35?style=flat-square"/>
</p>
