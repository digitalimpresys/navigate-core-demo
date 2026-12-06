# Prova Navigate Core

Pagina: https://digitalimpresys.github.io/navigate-core-demo/

Navigate Core in dimostrazione (Golfo di Trieste, dati simulati), in due modi:

- **Sul computer** (Mac, Windows, Linux) con Docker:
  `docker run -d --name navigate -p 8080:8080 -v navigate-dati:/var/lib/navigate --restart unless-stopped ghcr.io/digitalimpresys/navigate-core-demo`
  poi http://localhost:8080
- **Su un Raspberry Pi 5**: scarica `navigate-core-pi.tar.gz` dai [rilasci](https://github.com/digitalimpresys/navigate-core-demo/releases/latest) e segui la pagina.

Qui ci sono solo la pagina e la demo già compilata. Navigate Core è un aiuto alla navigazione: non sostituisce le carte nautiche ufficiali.
