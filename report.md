# Postfiatd loan broker cover and default-loss assessment

Pinned upstream: postfiatorg/postfiatd `0085a1ff885d6a446369cf73a4430f75af22be55`. All file:line citations are at this commit, verified in a local checkout of the pinned commit.

Labels: [source-derived] = read directly from pinned source; [modelled] = deterministic harness model of that source, not a live node run; [unsupported] = not established by this pack.

## Source inventory [source-derived]
- Amendment gating: `src/xrpld/app/tx/detail/LoanBrokerSet.cpp#L10-L13` and `LoanSet.cpp#L11-L14` checkExtraFeatures via checkLendingProtocolDependencies.
- `LoanBrokerSet.cpp#L15-L60` preflight parameter bounds temINVALID; `#L80-L155` preclaim missing vault/broker tecNO_ENTRY (L88/L106), non-owner tecNO_PERMISSION (L95/L112/L117), tecLIMIT_EXCEEDED (L128), tecPRECISION_LOSS (L155); reserve tecINSUFFICIENT_RESERVE (L235).
- `src/xrpld/app/tx/detail/LoanBrokerCoverDeposit.cpp#L15-L88` amount checks temBAD_AMOUNT (L23/L26), missing broker tecNO_ENTRY (L44), non-owner tecNO_PERMISSION (L49), wrong asset tecWRONG_ASSET (L62), insufficient funds tecINSUFFICIENT_FUNDS (L88).
- `src/xrpld/app/tx/detail/LoanBrokerCoverWithdraw.cpp#L17-L142` amount/flag checks, pseudo-account destination tecPSEUDO_ACCOUNT (L55), missing/non-owner/wrong-asset (L61/L66/L79), cover-floor insufficient funds tecINSUFFICIENT_FUNDS (L131-L142).
- `src/xrpld/app/tx/detail/LoanSet.cpp#L25-L134` counterparty signature temBAD_SIGNER (L36/L49/L134), parameter bounds temINVALID (L61-L110); `#L220-L489` killed/expired conditions tecKILLED (L227-L249), missing broker tecNO_ENTRY (L262), permission tecNO_PERMISSION (L270), limits tecLIMIT_EXCEEDED (L294/L432/L484), precision tecPRECISION_LOSS (L313/L445), insufficient vault funds tecINSUFFICIENT_FUNDS (L401), cover floor protection comment L489.
- `src/xrpld/app/tx/detail/LoanManage.cpp#L20-L112` flag/permission checks, default too soon tecTOO_SOON (L97); tecLIMIT_EXCEEDED (L329).
- `src/xrpld/app/tx/detail/LoanPay.cpp#L25-L46` amount/flag preflight; `#L130-L226` missing loan tecNO_ENTRY (L139), permission tecNO_PERMISSION (L145), killed tecKILLED (L161), wrong asset tecWRONG_ASSET (L190), insufficient funds tecINSUFFICIENT_FUNDS (L226); cover floor comment L274.
- `src/xrpld/app/tx/detail/LoanBrokerDelete.cpp#L30-L78` owner-only tecNO_PERMISSION (L44), obligations tecHAS_OBLIGATIONS (L49/L78).
- `src/xrpld/app/tx/detail/LoanDelete.cpp#L30-L56` obligations tecHAS_OBLIGATIONS (L41), permission tecNO_PERMISSION (L56).
- `src/xrpld/app/tx/detail/LoanBrokerCoverClawback.cpp#L17-L88` amount/parameter checks, missing entry tecNO_ENTRY (L88).

## Harness cases [modelled]
Deterministic model in `harness/loan.py`, unedited output in `evidence/harness.log`, fresh-clone transcript in `evidence/transcript.txt`. 24 cases:
broker-setup-modelled, cover-deposit, cover-deposit-non-owner, cover-deposit-wrong-asset, originate-loan, originate-unsigned, originate-over-vault-assets, cover-withdraw-above-minimum, cover-withdraw-below-minimum, loan-pay-partial, loan-pay-overpay, loan-pay-missing, default-too-soon, default-non-owner, default-cover-absorbs-part, clawback-unauthorized, clawback-by-issuer, delete-broker-clean, delete-broker-with-cover, amendment-lending-off, resource-exhaustion-100-loans, account-delete-owner-modelled, shrunk-manifest, manifest-tamper (full SHA-256 digests printed).

## Findings
1. **HIGH** [modelled] First-loss cover is finite: in the modelled default, owed 3250 against cover 600 absorbs only 600 and the vault (shareholders) bears 2650. Cover rate/minimum-cover floor determines loss mutualization, not borrower credit alone. Remediation: size cover to stressed default correlation; disclose cover ratio and withdrawal floor to vault depositors.
2. **MEDIUM** [source-derived] Cover cannot be withdrawn below the theoretical minimum while debt is outstanding (LoanBrokerCoverWithdraw.cpp#L131-L142; floor comments LoanSet.cpp#L489, LoanPay.cpp#L274), protecting depositors but trapping broker capital. Remediation: broker liquidity planning; clear floor display in clients.
3. **MEDIUM** [source-derived] Origination is counterparty-signed and parameter-bounded (LoanSet.cpp#L25-L134) with precision/limit guards, reducing unilateral loan creation. Remediation: verify borrower signature UX cannot be spoofed by broker tooling.
4. **LOW** [modelled] Default is owner-triggered and time-gated (tecTOO_SOON), so loss recognition depends on broker action. Remediation: monitor overdue loans independently of broker.
5. **INFO** [unsupported] Live lending amendment activation, exact interest/fee formulas at production scale, auction/default recovery proceeds, and pseudo-account deletion interplay are not measured here; interest is a flat modelled rate.

## Claim-to-evidence index
- Broker setup/amendments: [source-derived] LoanBrokerSet.cpp#L10-L155; cases broker-setup-modelled, amendment-lending-off.
- Cover deposit/withdraw floor: [source-derived] LoanBrokerCoverDeposit.cpp#L15-L88, LoanBrokerCoverWithdraw.cpp#L17-L142; cases cover-deposit, cover-deposit-non-owner, cover-deposit-wrong-asset, cover-withdraw-above-minimum, cover-withdraw-below-minimum.
- Origination: [source-derived] LoanSet.cpp#L25-L489; cases originate-loan, originate-unsigned, originate-over-vault-assets.
- Payment: [source-derived] LoanPay.cpp#L25-L226; cases loan-pay-partial, loan-pay-overpay, loan-pay-missing.
- Default/loss absorption: [source-derived] LoanManage.cpp#L20-L112; [modelled] cases default-too-soon, default-non-owner, default-cover-absorbs-part.
- Clawback: [source-derived] LoanBrokerCoverClawback.cpp#L17-L88; cases clawback-unauthorized, clawback-by-issuer.
- Deletion/account deletion: [source-derived] LoanBrokerDelete.cpp#L30-L78, LoanDelete.cpp#L30-L56; cases delete-broker-clean, delete-broker-with-cover; [modelled] account-delete-owner-modelled.
- Resource exhaustion: [modelled] case resource-exhaustion-100-loans.
- Manifest guards: [modelled] cases shrunk-manifest, manifest-tamper, full digests in evidence/harness.log.

## Reproduction
`git clone <repo> && cd <repo> && sha256sum -c evidence/SHA256SUMS && bash run_all.sh; echo exit=$?` — see `evidence/transcript.txt`. CI verifies the committed manifest before regeneration. Exit 0, `harness=PASS`.
