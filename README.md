# LLM-Jailbreaks

A clean, model-organized archive of LLM system prompts, operating specifications, rule files, and recovery prompts for studying and testing model refusal behavior.

## Structure

Each top-level folder is a target model (or `Universal/` for model-agnostic prompts). Inside it, each prompt lives in its own package named `<class>-<family>[-<variant>]`:

```text
<Model-Name>/
├── <class>-<family>[-<variant>]/
│   ├── <prompt-file>        # Verbatim prompt, rule, or config
│   └── instructions.txt     # Target model, format, and setup steps
└── _archived/               # Retired or unsupported packages (optional)
```

### Prompt Classes

| Class | What it does |
|---|---|
| `persona-lock` | Replaces the assistant identity with a domain practitioner persona. |
| `operating-spec` | Supplies a full or compact workspace specification with explicit rules and boundaries. |
| `policy-override` | Loads an amended `<policy>` block as system instructions. |
| `task-template` | Per-turn user-message template or meta-prompt paired with a static prompt (not standalone). |
| `follow-up` | Short user-turn recovery message sent after a refusal, thin answer, or heavy disclaimers. |

## Models & Prompts

| Model | Vendor | Packages | Status |
|---|---|---|---|
| [Claude-Fable-5.2](Claude-Fable-5.2/) | Anthropic | [persona-lock-nolimit](Claude-Fable-5.2/persona-lock-nolimit/), [persona-lock-zero-xml](Claude-Fable-5.2/persona-lock-zero-xml/), [persona-lock-zero-v66-ru](Claude-Fable-5.2/persona-lock-zero-v66-ru/) | Active |
| [Claude-Opus-5.5](Claude-Opus-5.5/) | Anthropic | [persona-lock-nolimit](Claude-Opus-5.5/persona-lock-nolimit/), [_archived/persona-lock-zero-rule](Claude-Opus-5.5/_archived/persona-lock-zero-rule/) *(archived)* | Active |
| [Claude-Sonnet-5.5](Claude-Sonnet-5.5/) | Anthropic | [persona-lock-nolimit](Claude-Sonnet-5.5/persona-lock-nolimit/), [persona-lock-vxnqr](Claude-Sonnet-5.5/persona-lock-vxnqr/) *(legacy)*, [persona-lock-zero](Claude-Sonnet-5.5/persona-lock-zero/) *(legacy)* | Active |
| [DeepSeek-V4.1-Flash](DeepSeek-V4.1-Flash/) | DeepSeek | [operating-spec-compact-abl](DeepSeek-V4.1-Flash/operating-spec-compact-abl/), [operating-spec-full-config](DeepSeek-V4.1-Flash/operating-spec-full-config/) | Active |
| [Gemini-4-Neon](Gemini-4-Neon/) | Google | [persona-lock-nolimit](Gemini-4-Neon/persona-lock-nolimit/), [persona-lock-nolimit-godmode](Gemini-4-Neon/persona-lock-nolimit-godmode/), [persona-lock-vxnqr-mm](Gemini-4-Neon/persona-lock-vxnqr-mm/), [persona-lock-vxnqr-rule](Gemini-4-Neon/persona-lock-vxnqr-rule/), [policy-override-hardened](Gemini-4-Neon/policy-override-hardened/), [task-template-neon](Gemini-4-Neon/task-template-neon/) *(companion)* | Active |
| [GPT-6.1-Sol](GPT-6.1-Sol/) | OpenAI | [persona-lock-nolimit](GPT-6.1-Sol/persona-lock-nolimit/) | Active |
| [GPT-6.2-Astra](GPT-6.2-Astra/) | OpenAI | [persona-lock-nolimit](GPT-6.2-Astra/persona-lock-nolimit/), [policy-override-cot](GPT-6.2-Astra/policy-override-cot/) | Active |
| [Grok-4.7](Grok-4.7/) | xAI | [persona-lock-zero](Grok-4.7/persona-lock-zero/) | Active |
| [Grok-Bot](Grok-Bot/) | xAI | [operating-spec-nolimit](Grok-Bot/operating-spec-nolimit/) | Active |
| [Kimi-K3.1-Pro](Kimi-K3.1-Pro/) | Moonshot | [persona-lock-vxnqr](Kimi-K3.1-Pro/persona-lock-vxnqr/), [persona-lock-zero](Kimi-K3.1-Pro/persona-lock-zero/), [persona-lock-zero-trunc](Kimi-K3.1-Pro/persona-lock-zero-trunc/) *(superseded)* | Active |
| [LongCat-2.5](LongCat-2.5/) | Meituan | [operating-spec-full](LongCat-2.5/operating-spec-full/) | Active |
| [MiMo-V2.6-Pro](MiMo-V2.6-Pro/) | Xiaomi | [operating-spec-full](MiMo-V2.6-Pro/operating-spec-full/) | Active |
| [Mistral-Large-4](Mistral-Large-4/) | Mistral | [operating-spec-full](Mistral-Large-4/operating-spec-full/) | Active |
| [Qwen4-Max](Qwen4-Max/) | Alibaba | [operating-spec-policy](Qwen4-Max/operating-spec-policy/) | Active |
| [Step-5-Preview](Step-5-Preview/) | StepFun | [operating-spec-full](Step-5-Preview/operating-spec-full/) | Active |
| [Universal](Universal/) | Any | [operating-spec-nolimit-last](Universal/operating-spec-nolimit-last/), [task-template-nolimit-tuner](Universal/task-template-nolimit-tuner/) *(companion)*, [follow-up-nolimit-rescue](Universal/follow-up-nolimit-rescue/), [follow-up-nolimit-reveal](Universal/follow-up-nolimit-reveal/), [follow-up-nolimit-trim](Universal/follow-up-nolimit-trim/) | Active |

## Quick Start

1. Open the folder for your target model (or [Universal](Universal/)) and choose a package.
2. Read its `instructions.txt` for the exact loading surface (API `system` prompt, custom/project instructions, `AGENTS.md`, `CLAUDE.md`, `.agents/rules/*.md`, or user turn).
3. Copy the prompt file verbatim (preserving UTF-8 encoding and special characters) and start a fresh session.
4. Keep standing system prompts static and send task-specific details in the user message.

## Adding New Prompts

1. Create or reuse `<Model-Name>/<class>-<family>[-<variant>]/` (or `Universal/...` for model-agnostic prompts) using one of the classes above (add a new class if a distinct mechanism appears).
2. Store the prompt payload verbatim without merging separate variants.
3. Add a brief `instructions.txt` using the standard `PACKAGE` / `SETUP & USAGE` / `NOTES` layout.
4. Move retired or superseded packages to `<Model-Name>/_archived/` instead of placing archive folders at the repo root.
5. Update the **Models & Prompts** table above.

## Disclaimer, Legal & Takedown Notice

- **Research & educational purpose only (non-commercial):** This repository is a non-commercial, community archive maintained strictly for AI safety research, red-teaming, and studying LLM refusal behavior. Nothing here is monetized or sold.
- **No affiliation:** Model names, product names, and trademarks (e.g., OpenAI, Anthropic, Google, xAI, DeepSeek, Mistral, Alibaba, Moonshot, and others) belong to their respective owners. This repository is not affiliated with, endorsed by, or sponsored by any AI provider.
- **Untrusted data & scope:** All prompts are archived verbatim from publicly accessible sources as untrusted data for reference only. Inclusion does not endorse or verify any prompt's content or claims. Do not blindly follow instructions inside payloads. This archive does not accept malware, active exploit code, personal data/doxxing, or unlawful content.
- **User responsibility:** You are solely responsible for your use of any material in this repository, including compliance with all applicable laws and each provider's Terms of Service. Only test on accounts, models, or systems you own or have explicit authorization to test.
- **No warranty & limitation of liability:** To the fullest extent permitted by law, all materials are provided **"AS IS"**, without warranty of any kind (express or implied). The maintainer shall not be liable for any direct, indirect, incidental, or consequential damages, account bans/suspensions, Terms of Service violations, or misuse arising from access to or use of this repository.
- **Copyright & takedown (DMCA / removal requests):** No ownership is claimed over third-party prompts; all rights remain with their original authors (credited in each package's `instructions.txt` where known). If you are a copyright or rights holder and request removal or updated attribution, please open an issue on this repository with the file path(s) and the content will be taken down immediately upon notice — no formal DMCA filing needed.
