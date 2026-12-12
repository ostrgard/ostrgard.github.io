Serves the public key of Svend's Tesla virtual key at
`/.well-known/appspecific/com.tesla.3p.public-key.pem`, where Tesla's Fleet API
fetches it. The private key stays on the Studio. See svend `docs/tesla-plan.md`.

`404.html` is also Svend's sign-in relay: an OAuth provider sends the browser
to `/svend/callback` (or `/tesla/callback`, Tesla's registered address), and the
page forwards it to the Svend origin carried in the `state`, only when that is an
https `*.ts.net` address. See svend `docs/services-plan.md`, "The relay".
