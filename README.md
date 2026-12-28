# Prova Navigate Core Major

Pagina: https://digitalimpresys.github.io/navigate-core-demo/

Navigate Core Major in dimostrazione (Golfo di Trieste, dati simulati), in due modi:

- **Sul computer** (Mac, Windows, Linux) con Docker:
  `docker run -d --name navigate -p 8080:8080 -v navigate-dati:/var/lib/navigate --restart unless-stopped ghcr.io/digitalimpresys/navigate-core-demo`
  poi http://localhost:8080
- **Su un Raspberry Pi 5**: scarica [navigate-core-pi.tar.gz](scarica/navigate-core-pi.tar.gz) e segui la pagina.

Qui ci sono solo la pagina e la demo già compilata. Navigate Core Major è un aiuto alla navigazione: non sostituisce le carte nautiche ufficiali.
