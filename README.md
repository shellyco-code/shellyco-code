<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:0d1117&height=3&section=header" width="100%"/>

```text
 ____  _          _ _          ____ _           _
/ ___|| |__   ___| | |_   _   / ___| |__   __ _| |__   __ _ _ __
\___ \| '_ \ / _ \ | | | | | | |   | '_ \ / _` | '_ \ / _` | '__|
 ___) | | | |  __/ | | |_| | | |___| | | | (_| | | | | (_| | |
|____/|_| |_|\___|_|_|\__, |  \____|_| |_|\__,_|_| |_|\__,_|_|
                      |___/
```

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1200&color=7EE787&center=true&vCenter=true&width=640&height=28&duration=2500&lines=%24+kubectl+get+pods+--all-namespaces;%24+triton+triage+--auto+--safety-rails%3Don;%24+gh+pr+list+--author+shellyco-code+--state+merged;%24+echo+%22open+to+internships%22)](https://github.com/shellyco-code)

[![Portfolio](https://img.shields.io/badge/portfolio-shellychahar.vercel.app-0d1117?style=flat-square&logo=vercel&logoColor=7EE787&labelColor=161b22)](https://shellychahar.vercel.app)
[![LinkedIn](https://img.shields.io/badge/linkedin-in%2Fshellychahar-0d1117?style=flat-square&logo=linkedin&logoColor=58a6ff&labelColor=161b22)](https://linkedin.com/in/shellychahar)
[![Email](https://img.shields.io/badge/mail-shellychahar57%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=ff7b72&labelColor=161b22)](mailto:shellychahar57@gmail.com)
![Status](https://img.shields.io/badge/status-open_to_internships-0d1117?style=flat-square&labelColor=161b22&color=7EE787)

</div>

---

```console
shelly@github:~$ neofetch
```

```text
       .--.          shelly@github
      |o_o |         ---------------------
      |:_/ |         OS:        India (UTC+5:30)
     //   \ \        Role:      Kubernetes / Cloud Native / AI agents
    (|     | )       Shell:     Go, Python, TypeScript
   /'\_   _/`\       Infra:     Kubernetes, Docker, Prometheus, GitHub Actions
   \___)=(___/       Building:  Triton (AI on-call agent for K8s), Mentora
                     Upstream:  40 merged PRs across 11 CNCF-style projects
                     Status:    open to internships
```

---

```console
shelly@github:~$ kubectl get projects -o wide
```

```text
NAME      READY   STATUS      STACK                                      EVIDENCE
triton    1/1     Running     Python, FastAPI, Groq, K8s, Prometheus     18/18 evals, v1.2.0
mentora   1/1     Running     React, Express, Firebase, Groq, Three.js   live demo, CI green
```

| Project | What it does | Links |
|---|---|---|
| **Triton** | AI on-call agent for Kubernetes. Detects unhealthy pods, investigates with an LLM tool-calling loop, and proposes fixes that pass deterministic safety rails before anything touches the cluster. Passes 18/18 on 6 recorded failure scenarios, including a prompt-injection case. | [source](https://github.com/shellyco-code/Triton) · [v1.2.0](https://github.com/shellyco-code/Triton/releases/tag/v1.2.0) |
| **Mentora** | Career coaching app: PDF resume analysis, deterministic job-fit scoring, server-graded quizzes and phased study roadmaps. | [live](https://mentora-liard-omega.vercel.app) · [source](https://github.com/shellyco-code/Mentora) |

---

```console
shelly@github:~$ gh pr list --author shellyco-code --state merged --json repository | jq 'group_by(.repository) | length'
11
```

```text
REPO                                 MERGED   WHAT I WORKED ON
kubescape/kubescape                  17       CEL parity tests, Kustomize/Helm remediation, --show-evidence
kubescape/k8s-interface              8        workload discovery, CronJob hashes, GKE provider detection
microcks/microcks                    3        API mocking and testing
kubescape/regolibrary                2        CSI secret-store rule fix, reviewPaths evidence
velero-io/velero                     2        backup and restore
sustainable-computing-io/kepler      2        energy monitoring fixes
goharbor/harbor-cli                  2        CLI bug fixes
+ kuadrant-operator, cytoscape-web, cgal, openml-python   1 each
```

<div align="center">

[kubescape](https://github.com/kubescape/kubescape/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [k8s-interface](https://github.com/kubescape/k8s-interface/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [microcks](https://github.com/microcks/microcks/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [regolibrary](https://github.com/kubescape/regolibrary/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [velero](https://github.com/velero-io/velero/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [kepler](https://github.com/sustainable-computing-io/kepler/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged) · [harbor-cli](https://github.com/goharbor/harbor-cli/pulls?q=is%3Apr+author%3Ashellyco-code+is%3Amerged)

</div>

---

```console
shelly@github:~$ cat skills.conf
```

```ini
[languages]
go          = learning, used in k8s-interface and Kubescape work
python      = daily driver (Triton, FastAPI)
typescript  = React / Node projects
sql         = SQLite, Firestore

[cloud_native]
kubernetes  = RBAC, controllers, pod failure triage
docker      = non-root, read-only containers
observability = Prometheus metrics
ci          = GitHub Actions

[ai]
agents      = tool-calling loops, untrusted-model design, evals
llm         = Groq (Llama / gpt-oss)
```

<div align="center">

![Go](https://img.shields.io/badge/Go-0d1117?style=flat-square&logo=go&logoColor=00ADD8&labelColor=161b22)
![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=3776AB&labelColor=161b22)
![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=3178C6&labelColor=161b22)
![Kubernetes](https://img.shields.io/badge/Kubernetes-0d1117?style=flat-square&logo=kubernetes&logoColor=326CE5&labelColor=161b22)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=2496ED&labelColor=161b22)
![Prometheus](https://img.shields.io/badge/Prometheus-0d1117?style=flat-square&logo=prometheus&logoColor=E6522C&labelColor=161b22)
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=009688&labelColor=161b22)
![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=61DAFB&labelColor=161b22)
![Firebase](https://img.shields.io/badge/Firebase-0d1117?style=flat-square&logo=firebase&logoColor=FFCA28&labelColor=161b22)

</div>

---

```console
shelly@github:~$ git log --oneline --graph -n 4
```

```text
* a1f3c2e (HEAD) Shipped Triton v1.2.0, 18/18 K8s failure evals passing
* 7b9d0e4 Contributing to Kubescape, Velero and other CNCF projects (40 merged PRs)
* 3c58a17 Improving Mentora: deterministic job-fit scoring, Zod validation, route tests
* 91e2f6b Learning Go, Kubernetes internals and DSA
```

---

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=shellyco-code&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=7EE787&icon_color=7EE787&text_color=c9d1d9" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shellyco-code&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=7EE787&text_color=c9d1d9" height="165"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=shellyco-code&bg_color=0d1117&color=7EE787&line=7EE787&point=ffffff&area=true&hide_border=true" width="100%"/>

```console
shelly@github:~$ echo "thanks for stopping by" && exit
```

</div>
