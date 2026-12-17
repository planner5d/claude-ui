# Subscription access responses

Use the native access policy and account context. A generic `access_required` result alone does not prove that a subscription is missing.

When the native result confirms that the required subscription is missing:
- Name the blocked feature and the required plan. Use the plan name from the native policy; do not guess a tier.
- State that the feature is unavailable without that subscription.
- Include [Planner 5D pricing](https://planner5d.com/pricing). Use this exact public URL, including in staging.
- Reply in the person's language. Give the explanation in the reply, not only in a tool receipt or technical report.

Example in Russian: “Импорт 3D-файлов недоступен без подписки Planner 5D Pro. Посмотреть тарифы: [Planner 5D](https://planner5d.com/pricing).”

Known native model-import requirements are Pro for binary 3D files and Premium or Pro for image/photo/link sources. B2B access and configured/owned models retain their native checks. For other features, read their own native policy.

If the person already has the required plan, report a subscription-state verification or synchronization problem. Preserve the active-plan evidence. Do not tell them that the subscription is missing or that another purchase is required.

Keep other causes separate: missing edit permission, an unavailable provider/tool, account changes, task limits, insufficient credits and failed jobs are not proof of a missing subscription. Explain the actual cause and its next step. A pricing link does not repair a technical error.

Preserve the native access denial, operation/request IDs and accepted work. Do not bypass checks or start an upgrade/purchase through model tools.
