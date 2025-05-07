On January 12, 2025, our community members reported a vulnerability affecting the $OPCAT token. CAT Protocol swiftly identified and contained the incident. Working alongside security experts, we’ve traced all funds across multiple blockchains and exchanges, successfully identifying the attacker. In collaboration with these exchanges, we’ve obtained his complete identity and are coordinating with law enforcement. Additionally, we’ve contacted him directly, offering a white-hat bounty in exchange for his cooperation. We resolved the issue amicably without any user losses.

We are committed to transparency and will share the full details of the incident, from detection to resolution, including the successful burning of all extra tokens. Together, we are building a stronger and safer future for CAT Protocol.

## Event Summary
- Incident: Unauthorized minting of $OPCAT tokens.
- Detection Date: January 12, 2025.
- Resolution Date: April 28, 2025.
- Impact: 1.2 million $OPCAT tokens were artificially minted.
- Outcome:
    - The incident was resolved amicably.
    - The full supply integrity was restored through token burning.
    - A hotfix was implemented and deployed by exchanges and applications.
    - CAT Protocol contracts were upgraded to version 2 and underwent an audit.

## Timeline
- December 15, 2024: Unauthorized minting commenced.
- January 12, 2025: The incident was detected, trading was paused, and an investigation was launched.
- January 13, 2025: A partnership with SlowMist was initiated.
- January 14, 2025: The hotfix was deployed to exchanges and applications.
- January 18, 2025: Affected assets were returned by the individual(s).
- January 26, 2025: 1.2 million $OPCAT tokens were burned, and the incident was resolved.
- April 17, 2025: CAT Protocol version 2 source code was upgraded, and the audit by SlowMist was completed.

## Root Cause Analysis
- Vulnerability:
The contract contained a bug that allowed unauthorized token creation when transferring CAT20 tokens.
In essence, the `transferGuard` was susceptible to a `sliding window attack`. The guard state maintained an array of token amounts, which were verified against a hash value. However, the hash value was calculated by concatenating all the amount bytes, which gave the attacker the ability to input the amount arbitrarily.

For instance, if two input token amounts were both `0x5027`, which represents 100.64 in decimal, and the array was expected to contain [0x5027, 0x5027]. However, in our case, the array was modified to [0x502750, 0x27], which could significantly increase the input token amount from the air. These additional tokens were created as a result.

Here’s the code reference:
https://github.com/CATProtocol/cat-token-box/blob/f276adc376aaecb8bd292237d87866416f4e2c29/packages/sdk/src/contracts/token/guardProto.ts#L23
```
static stateHash(_state: GuardConstState): ByteString {
    let inputOutpointAll = _state.tokenScript
    for (let i = 0; i < MAX_INPUT; i++) {
        inputOutpointAll += int2ByteString(_state.inputTokenAmountArray[i])   // <-  here’s the root cause by just joining the `amount` data in bytes together
    }
    return hash160(inputOutpointAll)
}
```
- Exploit Details: Refer to Appendix.

## Impact Assessment
- Financial: Temporary supply inflation, with no lasting impact after the burn.
- User Funds: No user wallets or assets were lost.
- Platform Integrity: The core systems remained unaffected.

## Actions Taken
- Paused trading and deployed hotfixes.
- Repurchased and burned 1.2 million $OPCAT tokens to maintain the maximum supply of 21 million tokens.
- Upgraded the CAT protocol smart contracts.
- Engaged in a full audit with security partners.

CAT Protocol remains committed to security, transparency, and strengthening the trust of our community.
We express our gratitude to our community, particularly @SlowMist_Team, for their invaluable assistance.

## Audits

- SlowMist: [report](https://raw.githubusercontent.com/CATProtocol/cat-token-box/refs/heads/v2/audits/cat-token-box%20-%20SlowMist%20Audit%20Report.pdf)

## Appendix
### Minting transactions
```
ddf0735c6ecf2500ffced2b15175370c76107ddd0b7c7f466fd609be01d35f2f
0a6d8c95e9c3ab79bb171c0a380ad1565e1ea8d8291684e539ccf18ba5036d45
5b0141124ccb785eaf31ce4acb554940698f2015aeaf7f841a6890bbbb53cdd9
6d048d3328d276c11150749392dae24ab975f23ab5f37791bf2b35dde8faab28
17d97ce953437e5447d921b33cb3abc08b5ea39a63a14fd6cf34030b5a968f8e
08f623d2f4605165c0e00381614f3f4df694e911f81d2bade8a0c7af36366734
a355ad7ca49f64c59d2a8126b8e5130fb0513fa029773fbbee28dbf04cbf914e
0558e7c103ce10f2bd34e84aa91e955a8e1c2e2d0587d015195dcc814cda18b1
25b579474cd60e9e5ec96ce9630a10dbc913e7443d2b2b95df25eecab5d3303c
c0de8c17badb0b8054e1823c7e7b1d12a7995ab6fd6033923e794b52489c64cf
4474a07a8bb9235e35dfea4b3772cbd17df71f1b19ddbaeadb3dc158d26f9566
19ec95eae4c8fab69626cc027ae109aa3654136eab19bfc642c8865bbb521cc1
8c23ddae169b932e1e888e5f50f67f461f711d478e7f68982acb12cf3d243c5a
9b37c8a658cb25ab429a674be285f613157d2a71799839f3a64ea5c6fac8eead
eb938f1eb0be486f815ae0c3796b9794f39af462d031402ab9ed427b3be058ce
e46f337f2dd6d2146049404ea61906dfe1d77af9464128961847ec227df8a50b
faf23fa381296e29cdfeb23d76cd48eccd144060a2656fb0327cce3e357ec593
0fcb7f4f820f554cff4f4b3c5ca0639a1adb0350010604bab8efd917e4d8e22f
e092d3d706ac190c0a05a238f9b09c35ad8e90606a75bffb2821d295ad7f3782
947574ec1866a6577bc122196216c945c960f3058f9802bdc8f277a3317d66f1
611cc0ebe42003aaa27483a091d25fd55be124ecd2bf4c8c2386e728ec1cef35
ccef189321282cb2367457f173eeb6173709dfc2a3c4f5e0d8014f06f1ef4a72
bfea6078b41be4abdf13502b6f0076d599d3d58f25c4264307098e4f23dde95e
```
### Burn transactions
https://fractal.unisat.io/explorer/tx/29c4d35f2b19df53dd74bf5f55a784a33f222528273e980c1223f08572f5d843 (1 OPCAT burned)

https://fractal.unisat.io/explorer/tx/cb6586caa57ca6c33386ecc067a5f2fc8fb8b42a6b31259dd2890067fa4fdb76 (1,203,331.24 OPCAT burned)

