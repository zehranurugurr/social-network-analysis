# Enron Email Network — Phishing Propagation Modeling via SEIR

**Course:** Social Network Analysis  
**Advisor:** Özgür TONKAL  
**Student:** Zehra Nur Uğur (221118064)

---

## Overview

This project models how a phishing attack would spread through the Enron corporate email network using a **SEIR (Susceptible–Exposed–Infectious–Recovered)** epidemic model applied to a real directed weighted graph. The dataset originates from the 2001–2002 Enron accounting scandal, which led the U.S. Federal Energy Regulatory Commission to release the company's internal emails to the public.

**Core research question:** From which starting node does a phishing attack spread fastest and widest in the Enron email network, and how much does protecting critical nodes slow the attack?

---

## Dataset

| Field | Detail |
|---|---|
| Source | [Kaggle — Enron Email Dataset](https://www.kaggle.com/datasets/wcukierski/enron-email-dataset) |
| Raw data | 517,401 emails · ~150 employees |
| Analyzed scope | 2000–2002 · top 150 most active employees · 240,457 emails |
| Nodes / Edges | 150 nodes / 1,956 edges |
| Graph type | Directed & weighted |
| Format | CSV (`from`, `to`, `date`) |

Preprocessing: only `@enron.com` internal exchanges were kept, the 2000–2002 period was filtered, and the top 150 employees by out-degree were selected.

---

## Network Structure

| Metric | Value | Interpretation |
|---|---|---|
| Nodes | 150 | Top 150 active employees |
| Edges | 1,956 | Directed email relationships |
| Density | 0.0875 | Sparse graph |
| Avg out-degree | 13.04 | Each employee mails ~13 others |
| Max out-degree | 52 | Ginger Dernehl — most active sender |
| Clustering coefficient | 0.0047 | Low — hierarchical communication |
| Diameter | 7 | Longest shortest path |
| **Avg path length** | **2.74** | **Small-world effect** |
| Max edge weight | 827 | Densest communication pair |

An average path length of 2.74 means any two employees are connected through ~3 hops — an ideal propagation environment for phishing.

---

## Centrality Analysis

| Metric | Top Node | Value | Significance |
|---|---|---|---|
| Out-Degree | Ginger Dernehl | 0.349 | Best phishing seed — reaches most people |
| Betweenness | Sally Beck | 0.188 | Critical cross-community bridge |
| Closeness | John Lavorato | 0.515 | Fastest network reacher |
| Eigenvector | Susan Mara | 0.415 | High indirect influence |
| PageRank | Jeff Dasovich | 0.053 | Receives mail from important nodes — appears trustworthy |

---

## Community Detection

| Method | Communities | Modularity | Result |
|---|---|---|---|
| **Louvain** | **6** | **0.4551** | Primary method — best performance |
| Greedy Modularity | 7 | 0.4528 | Confirms Louvain |
| Label Propagation | 2 | 0.0527 | Collapsed — unsuitable for dense graphs |
| Girvan-Newman | 5 | 0.1012 | Insufficient for this density |

Louvain partitions the network into 6 communities. The largest community covers 67 nodes (44.7% of the network). Sally Beck, Phillip Allen, and Kenneth Lay all reside in Community 0, marking it as a structurally critical cluster.

---

## SEIR Phishing Simulation

### Model States

| State | Meaning |
|---|---|
| S — Susceptible | Has not received a phishing email |
| E — Exposed | Received the email, deciding whether to click |
| I — Infectious | Clicked the link; account compromised; actively forwarding attacks |
| R — Recovered | Account detected and cleaned by IT |

### Parameters

| Parameter | Value | Description |
|---|---|---|
| β_base | 0.05 | Base exposure probability |
| σ | 0.25 | E→I transition rate (~4 steps decision lag) |
| γ | 0.05 | IT detection & cleanup rate |
| Attack hour | 09:00 | Peak traffic (Houston) — maximum β |
| Monte Carlo | 30 runs | Stochastic average |

Edge weights amplify β: emails from frequent contacts appear more trustworthy. The 09:00 peak traffic hour is modeled as the highest-risk window.

### Simulation Results

| Scenario | Peak I | Peak t | Total R | % Affected |
|---|---|---|---|---|
| Hub — Ginger Dernehl | 58 | t=33 | 130 | **86.7%** |
| Max Betweenness — Sally Beck | 63 | t=29 | 132 | **88.0%** |
| CEO — Kenneth Lay | 60 | t=31 | 130 | **86.7%** |
| Low-degree — Randy Lebeau | 29 | t=58 | 67 | **44.7%** |

**Starting node matters enormously:** hub/bridge seeds infect ~87% of the network while a low-degree seed reaches only ~45%.

### Protection Comparison (k=50 nodes protected)

| Strategy | Affected Nodes | % Affected |
|---|---|---|
| No protection | 132 | 88.0% |
| **Targeted (top hubs)** | **101** | **67.1%** |
| Random | 126 | 84.0% |

Targeted protection of 50 hub nodes reduces infections from 132 → 101. However, even with this protection 67% of the network remains at risk, confirming that **individual account protection alone is insufficient**.

---

## Temporal Analysis: Enron Scandal Effect

Email traffic peaked after the Skilling resignation (August 2001) and collapsed with the bankruptcy (December 2001). Kenneth Lay's betweenness centrality rose from ~0.00 in normal times to 0.085 during the scandal period — a structural shift invisible to static analysis, underscoring the necessity of temporal network analysis.

---

## Repository Structure

```
├── data/
│   └── enron_edges.csv          # Preprocessed directed edge list (from, to, date, weight)
├── notebooks/
│   ├── Enron_Email_Data_Preprocessing.ipynb   # Data extraction & cleaning
│   └── SNA_Mail.ipynb           # Full analysis: centrality, communities, SEIR simulation
├── images/
│   ├── genel_ag_grfk.png        # Overall network graph
│   ├── derece_kenar_dglm.png    # Out-degree & edge weight distributions
│   ├── e_posta_zaman_dglm.png   # Time-based traffic analysis
│   ├── merkezilik_analizi.png   # Centrality analysis (4-panel)
│   ├── topluluz_analizi.png     # Community detection (Louvain)
│   ├── enron_e_posta_trafik.png # Email traffic 2000–2002 timeline
│   ├── skandal_betweenness.png  # Betweenness: normal vs scandal period
│   ├── SEIR.png                 # SEIR simulation — 4 seed scenarios
│   └── SEIR_karsltrma.png       # Targeted vs random protection comparison
└── README.md
```

---

## Key Findings

1. **Small-world topology** (avg path length 2.74) makes the Enron network highly susceptible to rapid phishing spread.
2. **Seed node selection is critical** — betweenness-central nodes (Sally Beck, 88% infected) are more dangerous starting points than even the highest out-degree hub.
3. **Temporal analysis is essential** — Kenneth Lay's centrality shift during the scandal is invisible to static metrics.
4. **Targeted protection outperforms random** (67.1% vs 84.0% affected), but no single-layer defense is sufficient at scale.

---

## Dependencies

```
networkx
pandas
matplotlib
python-louvain (community)
scipy
```

---

## References

- Klimt, B., & Yang, Y. (2004). *The Enron corpus: A new dataset for email classification research.* ECML 2004, LNCS 3201, 217–226.
- Cohen, W. W. (2015). *Enron email dataset.* Carnegie Mellon University. https://www.cs.cmu.edu/~enron/
- Blondel et al. (2008). Fast unfolding of communities in large networks. *J. Stat. Mech.*, P10008.
- Hethcote, H. W. (2000). The mathematics of infectious diseases. *SIAM Review*, 42(4), 599–653.
- Watts, D. J., & Strogatz, S. H. (1998). Collective dynamics of 'small-world' networks. *Nature*, 393, 440–442.
- Barabási, A.-L., & Albert, R. (1999). Emergence of scaling in random networks. *Science*, 286, 509–512.
