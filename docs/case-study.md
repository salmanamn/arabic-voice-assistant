# Case study: Arabic voice assistant

Project 4 of the Cloud AI Architect portfolio: speech AI on Kubernetes, and later a tenant of
[secure-ai-platform](https://github.com/salmanamn/secure-ai-platform). The architecture is in the
[README](../README.md#architecture); every decision is in [decisions.md](decisions.md)
([index](decisions-index.md)), every number below links to the evidence the scripts wrote.

## The problem

Ask a question out loud in Arabic, Gulf dialect included, and hear the answer spoken back, built from open
components that run on a CPU. The questions were how long a turn takes on a laptop and on one cloud node, what the
time is spent on, and whether it can run on AKS with no key anywhere and with outbound traffic limited to the few
hosts it needs. And every model and image had to be one that could be named, pinned and, where its licence forbade
publishing, kept private.

## What was built

- **Three services on OpenAI's audio and chat routes:** faster-whisper for speech to text, an LLM for the answer,
  Piper for the voice, behind a gateway with one `openai` client, so any step can move to a hosted service by
  changing a URL ([D1](decisions.md), [D10](decisions.md)).
- **Pinned models outside the images:** a Job downloads them into a volume and checks them against
  `models.lock.json`, and every pod that mounts them checks again ([D4](decisions.md), [D20](decisions.md),
  [D24](decisions.md)).
- **The same chart everywhere:** Docker Compose, minikube, k3s in CI and AKS; the restricted Pod Security Standard,
  read-only roots and default-deny network policies on every pod ([D29](decisions.md), [D30](decisions.md),
  [D32](decisions.md)).
- **AKS through CI:** Terraform for the cluster, ACR and Azure OpenAI, gated on its plan, applied and destroyed by CI
  the same evening; the gateway reaches Azure OpenAI with a workload identity; the operator's kubectl reaches one
  namespace ([D41](decisions.md), [D45](decisions.md), [D49](decisions.md), [D52](decisions.md)).
- **An optional Azure AI Speech backend,** keyless, compared once against the pods on the same cluster
  ([D59](decisions.md), [D60](decisions.md)).

## Three decisions

1. **Models chosen by rules written before the numbers, against a time budget** ([D16–D18](decisions.md)). A turn
   had 7 s from the end of the question to the start of the answer, split per stage. A model qualified only within
   its stage's budget, then the most accurate one won. Whisper large-v3-turbo was more accurate but took 8.99 s per
   utterance against 2.5 s, so `stt-small` won. The best laptop chat model answered 54 % of the questions correctly,
   below the 80 % bar, so it was named what it was: a stand-in until Azure OpenAI answered on AKS.
2. **Egress by host name, and the cluster version pinned for it** ([D44](decisions.md), [D53](decisions.md)). The
   model Job and the gateway reach only named hosts through Cilium FQDN policies, with DNS itself filtered to those
   names; Azure Firewall, at 0.40 to 1.25 USD an hour for a lab evening, was turned down. The first AKS evening
   failed on it: from Kubernetes 1.37 AKS sends pods' DNS to a cache on the node, which the policies didn't allow,
   and azurerm can't turn that off. The cluster went back to 1.36, and a Conftest rule now refuses 1.37 until
   either the provider or the DNS rules catch up.
3. **The cluster runs CI's tested bytes, and the GPL images stay private** ([D38](decisions.md),
   [D61](decisions.md)). The gateway and the model Job are published to GHCR from `main` and imported by digest.
   The speech images bundle GPL code (Piper, PyAV's encoders), so they are never published: the deploy job pushes
   the exact image artifact CI tested into the stack's private registry, and the chart refuses an image without a
   digest. The code itself is MIT.

## Results

| What | Result | Evidence |
|---|---|---|
| A turn on AKS, 20 recorded questions | p90 3.34 s (p50 2.90 s) against 7 s; every stage within its budget | [m8-turns](evidence/m8-turns.md) |
| The same on minikube, laptop CPU | p90 9.71 s, every stage over its budget | [m5-turns](evidence/m5-turns.md) |
| Autoscaling speech to text on AKS | 1 → 2 → 1 replicas; throughput up about 55 % (on the laptop a second replica added nothing) | [m8-hpa](evidence/m8-hpa.md), [m5-hpa](evidence/m5-hpa.md) |
| Network flows | 44/44 on minikube, 53/53 on AKS with FQDN policies, 67/67 with Azure Speech | [m5-netpol](evidence/m5-netpol.md), [m8-netpol](evidence/m8-netpol.md), [m9-netpol](evidence/m9-netpol.md) |
| Azure AI Speech against the pods | recognition better (WER 11.3 % against 18.3 %, mostly on Gulf speech); synthesis 1.19 s against 0.30 s, over its budget | [m9-speech](evidence/m9-speech.md) |
| The operator's access | one namespace: no nodes, no `kube-system`, no admin kubeconfig | [m8-access](evidence/m8-access.txt) |
| Infrastructure gate at M7 | 24/24 broken plans denied | [m7-iac-gate](evidence/m7-iac-gate.txt) |

## Cost

From Cost Management: **2.16 USD for both M8 evenings**, the failed one included, 2.11 USD of it the one node,
about 0.65 USD per node-hour ([m8-cost](evidence/m8-cost.txt), [D57](decisions.md)). The control plane on the Free
tier costs nothing, and a 4-hour evening would be about 2.6 USD. The Speech evening's own cost wasn't separated: its
cost file's window also holds M8's second evening and shows no Speech line ([m9-cost](evidence/m9-cost.txt),
[D60](decisions.md)). The decisions that kept it cheap were one node sized from the measured threads, FQDN policies
in place of a firewall, and a stack that existed only while it was used ([D42](decisions.md),
[D44](decisions.md)).

## What I would change

- **Kubernetes 1.37 with DNS rules that reach the node's cache,** instead of a version pin that will age
  ([D53](decisions.md)).
- **A real chat evaluation.** 24 questions scored by whether an accepted answer appears find only gross differences,
  and say nothing about what else the model asserts ([D17](decisions.md)).
- **Azure recognition with Piper's synthesis.** Each step switches separately, and that pairing keeps the better
  recognition without the slower voice ([D60](decisions.md)).
- **Streaming and conversation memory.** One utterance in and one out keeps the measurement clean, but a voice
  assistant people use would stream both ways ([D1](decisions.md), [D10](decisions.md)).
- **Private endpoints.** The API server and Azure OpenAI were public and Entra-only here; the capstone took the
  private path ([D41](decisions.md)).
