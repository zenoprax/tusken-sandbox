**`tusken-sandbox`** is agentic isolation using Podman to turn `$PWD` into a safer space.

Coding agents are stochastic general-purpose programs and therefore cannot be trusted.
My approach is a minimal Debian image with just enough configuration and permissions to run an agent harness.
Only Opencode is configured at the moment.

I just invoke `oc` as a shell alias for the included bash wrapper and whatever directory I'm in becomes `/workspace` with no writable access to anything else on the host system.

`$HOME` is set to `.opencode/home` within the project directory.

Set your API key with `podman secret`. For example, with OpenRouter:
`printf '%s' "$YOUR_API_KEY_HERE" | podman secret create openrouter_api_key -`

---

## **tusken**?

As in *Tusken raiders* [^tusken]. Tatooine is a big sandbox and they are free to do what they like there!

<p align="center">
  <img src="tuskens.jpg" width="500" alt="Tusken Raiders on Tatooine">
</p>

Rather than contain them in more austere environments such as `firejail` where the exchange rate of utility for security is suboptimal I have instead chosen an environment more similar to LLM training data. This is justified on the basis that they are more *negligent* than *malicious* and that I will not be letting an agent run unattended for hours on end (like the AI labs do) which influences the threat model significantly.

There are many agentic jails but this one is mine. Other solutions I investigated were either doing:
- **too much** making it too easy to accidentally expose something.
- **too little** such as Docker with `cap-add=CAP_SYS_ADMIN` or fully privileged!

[^tusken]: Image sourced from [starwars.fandom.com](https://starwars.fandom.com/wiki/Tusken_Raider).
