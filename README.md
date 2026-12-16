# CounterSign

ASL at the service counter, built for the Sign-Speak IRIS 5 Hackathon
($5,000 / $1,500 / $1,000; deadline 2026-12-31 23:59 ET).

A Deaf customer signs at a pharmacy, clinic or bank counter. Sign-Speak
IRIS 5 (`iris.5.glance`) translates the ASL video into big, clear English
for staff. Staff reply by typing or with one-tap reply cards. The customer
confirms before anything is dispensed, charged or rescheduled. CounterSign
stores no video and no transcript.

## Try it
Open `index.html` (or the GitHub Pages link). **Sample mode needs no key.**
For a real translation, paste your own Sign-Speak secret key into the page:
it lives only in tab memory and is sent only to `api.sign-speak.com`.
For production, deploy `proxy/worker.js` (Cloudflare Worker) so the key
stays server-side.

## API use
1. `POST /v1/files` (multipart, `purpose=input` before `file`)
2. Poll `GET /v1/files/{id}` until `ready`
3. `POST /v1/sign/translations` with `model: iris.5.glance`, `Idempotency-Key`
4. Poll `GET /v1/sign/translations/{id}` until `completed`, show `text`

Verified 2026-12-16: `GET /v1/models` returned 200 with iris.5.glance active.

## Safety
If a translation is unclear, CounterSign asks the customer to re-sign or
type. It never guesses about medicine, money or appointments. Quick cards
cover allergy, pain, pickup, rescheduling and payment with zero API cost.
