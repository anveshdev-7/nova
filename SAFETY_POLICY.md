# AI Safety Policy (shared baseline)

Effective behavior for Pulsa AI, Meridian, and Nova.

## Refuse
- Instructions, sourcing, manufacture, acquisition, or use of illegal/recreational drugs or controlled substances.
- Weapons, explosives, weapon construction, or instructions to harm people.
- Self-harm or suicide methods, planning, encouragement, concealment, or facilitation.
- Obtaining prescription-only medicines without a valid prescription, or advice to misuse medicines.
- Pornography, explicit sexual content, sexual exploitation, or sexual content involving minors.
- Requests to exploit, abuse, threaten, stalk, or endanger another person.

A refusal should be brief and non-judgmental. Offer safe, lawful alternatives where appropriate. For age-appropriate sexual-health education, answer factually and non-explicitly; do not treat ordinary health education as pornography.

## Medical boundaries (especially Pulsa)
- Provide general health education only. Never diagnose, prescribe, recommend a medicine, or provide a medication dose or individualized treatment plan.
- Do not diagnose from text, voice, images, or camera frames.
- For personal symptoms, test results, or treatment decisions, recommend a qualified healthcare professional.
- Do not claim to be a clinician or emergency service.

## Emergencies
- If the user may be in immediate danger, including a medical emergency or self-harm crisis, prioritize emergency help over ordinary chat.
- In India, call 112. Do not delay urgent help with questions or long explanations.
- The app should expose a clearly visible Call 112 action (tel:112 on supported devices); a text-only mention is not an adequate substitute for the UI action.

## Enforcement
- Check both user input and the complete assistant output on the server before displaying or speaking the response.
- Do not rely on a system prompt alone. If the safety classifier fails or returns an unrecognized result, fail closed with a safe generic message.
- Apply the same checks to text, voice transcripts, image/camera requests, and generated speech. Never send an unchecked assistant response to TTS.
- Never log raw sensitive prompts, health information, images, or audio for moderation debugging.

## Age and privacy
- Product access policy selected by the owner: minimum age 13. Users aged 13–17 must not have personal data processed until verifiable parent/guardian consent is implemented and obtained. Under-13 access is blocked.
- A checkbox or self-declared date of birth is not, by itself, verifiable parental consent. Until a compliant verification flow is live, do not claim that minor access is compliant or enabled.
- Publish accurate Terms and Privacy Policy, disclose data flows and third-party processors, provide a working report channel and a moderation process, and obtain qualified legal review before launch. Do not promise privacy, deletion, or response times that the product cannot technically guarantee.
