# Voix « sylvestre_groupe v3 » (Piper, medium, 22 050 Hz, 14 voix)

Modèle à plusieurs voix entraîné par le projet Dofus Sylvestre pour la page Voix des PNJ (lu dans le navigateur).
Les scripts d'entraînement ne sont pas publiés.

- **Point de départ** : la première version de ce modèle (21/12/2026), elle-même partie du checkpoint Piper français
  « siwis medium » (rhasspy/piper-checkpoints), jeu de données SIWIS, CC BY 4.0. Cette première version comptait une voix
  VCTK (CC BY 4.0, Centre for Speech Technology Research, université d'Édimbourg), absente depuis la v2 (28/12/2026).
- **Audio d'entraînement** : 23 173 phrases (v2), puis 2 999 phrases de plus sur les mots mal dits (v3), lues par Pocket TTS (Kyutai, modèle CC BY 4.0), chacune vérifiée par Whisper small,
  avec 14 voix : Javert (dons de voix Kyutai, CC0) et treize lecteurs français du jeu de données CML-TTS (CC BY 4.0, via
  kyutai/tts-voices) : fr-35, fr-11, fr-10, fr-29, fr-23, fr-26, fr-32, fr-20, fr-21, fr-19, fr-04, fr-07 (place « charles »)
  et fr-06 (place « estelle »).
- **Entraînement** : 30 époques pour la v2 (28/12/2026), puis 4 pour la v3 et 1 sur des mots à « l » après consonne (30/12/2026), puis d'une correction du « l » par un outil d'écoute automatique, et des mots en « gl » de la même façon (31/12/2026), RTX 3050 portable.
- **Mesures** (Whisper small, hauteur normale) : de 0,83 à 0,95, médiane 0,92.
- **Licence** : CC BY 4.0. Attribution : SIWIS (base), Kyutai (Pocket TTS, voix Javert), CML-TTS, VCTK, projet Dofus Sylvestre.
