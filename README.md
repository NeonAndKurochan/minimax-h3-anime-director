# MiniMax H3 Anime Director

**An independent MIT-licensed agent skill for anime and 2.5D video prompt direction.**

Inspired by [nuyoah's Kling 4.5 Anime Director](https://github.com/nuyoah-ai-works/kling45-anime-director), adapted to MiniMax H3's prompt structure, local rehearsal and controlled comparisons.

- Focus detail on the indispensable visual moment rather than micromanaging every gesture (80/20).
- Coordinate staging, camera, cause/effect, acting and synchronized sound.
- Distinguish T2VA, I2VA, FL2VA, L2VA and Ref2VA; check mode support in your installed workflow.
- Review local outputs and compare models with matching settings.

## 日本語

Kling 4.5向けの監督スキルの演出原則を参考に、MiniMax H3向けのプロンプト設計に再構成した非公式スキルです。剣の打ち合い、空中アクション、感情演技、会話、雨のある情景などの演出に対応します。

80%はモデルの自然な演技に委ね、重要な20%の決定的な瞬間を具体化する考え方を採用。実際のカメラ位置・動き・アクションの因果・効果音のタイミングを揃えます。既存ローカル環境で使うことを想定し、モデルやComfyUIのインストール・実行設定は変更しません。

## Install / 導入

Download or clone this repository and copy the complete folder named `minimax-h3-anime-director` into your agent's skills directory (for Codex, `~/.codex/skills/`). Keep the `references/` folder and license. Reload skill discovery in your host if necessary.

Example request:

> Use $minimax-h3-anime-director to create a 10-second I2VA prompt for two anime performers having a friendly fantasy sword sparring match. Use the attached start frame. No background music.

The skill returns direction and prompts. It does not download models, run generation, spend credits or post externally.

## Status

v0.1.0: The direction approach was used in local MiniMax H3 I2VA comparison experiments (seven themes, 14 outputs). This release packages those principles and includes fresh illustrative examples. The packaged skill itself and all model modes have not undergone a full end-to-end regression; results depend on model, inputs, and inference implementation. No claim of a controlled skill-versus-no-skill improvement.

## License

[MIT](LICENSE). Upstream attribution and details: [SOURCE.md](SOURCE.md). Model licensing is separate. No model weights or media assets are included.
