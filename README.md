# LeadFlow: Inbound Lead-to-CRM Pipeline (n8n + HubSpot API)

**A web form that catches inbound leads, cleans the data, and creates or updates the contact in HubSpot automatically, with no duplicates.**

Built with n8n (self-hosted) and the HubSpot CRM v3 API. Personal learning project; all demo leads and companies are fictional.

![LeadFlow workflow](1-workflow.png)

---

## The problem

Inbound leads arrive messy. People type `  daniel ` instead of `Daniel`, `CARLOS.MENDEZ@EXAMPLE.NET` instead of a lowercase email, and they fill in the same form twice. Copied straight into a CRM, that means ugly records, broken personalization, and duplicate contacts, so two reps can end up chasing the same person.

## What LeadFlow does

1. **Captures** the lead through a 7-field web form (n8n Form Trigger).
2. **Cleans** it: trims spaces, fixes capitalization on names and company, lowercases the email.
3. **Creates or updates** the contact in HubSpot through the CRM v3 **batch upsert** endpoint, matched on email. A repeat submission updates the existing contact instead of creating a new one.

```
Web form  ──►  Clean & normalize  ──►  HubSpot upsert (match on email)
(n8n Form)     (n8n Edit Fields)        (HTTP Request → CRM v3 API)
```

## Screenshots

**The form** (required fields marked; Work Email uses the Email type, so the browser blocks badly formatted addresses):

![Form](2-form.png)

**Before → after cleaning** (input on the left, cleaning expressions in the middle, clean output on the right):

![Cleaning](3-cleaning-before-after.png)

**Clean contacts in HubSpot** (one record per person, even after repeat submissions):

![HubSpot contacts](4-hubspot-contacts.png)

## How it works

| Step | n8n node | What it does |
| --- | --- | --- |
| 1 | **On form submission** (Form Trigger) | Fields: First Name, Last Name, Work Email, Company, Company Size (dropdown), Role, Message. The first five are required. |
| 2 | **Edit Fields** | Renames fields to HubSpot property names and cleans them. Names and company: `.trim().toLowerCase().toTitleCase()`. Email: `.trim().toLowerCase()`. |
| 3 | **HTTP Request** | `POST https://api.hubapi.com/crm/v3/objects/contacts/batch/upsert` with `idProperty: "email"`. Auth: `Authorization: Bearer <HubSpot service key>`. |

The request body is built with `JSON.stringify`, so quotes and line breaks in a message can't break the JSON:

```js
{{ JSON.stringify({
  inputs: [{
    idProperty: "email",
    id: $json.email,
    properties: {
      email: $json.email,
      firstname: $json.firstname,
      lastname: $json.lastname,
      company: $json.company,
      jobtitle: $json.jobtitle,
      message: $json.message
    }
  }]
}) }}
```

**Why upsert matters:** HubSpot uses the email as the unique key. Because the email is cleaned to lowercase first, `MARIA.LOPEZ@example.com` and `maria.lopez@example.com` match the same contact. The API response confirms it with `"new": false`, and the contact's create date stays the same while the job title updates.

## Testing

| Test | Input | Result |
| --- | --- | --- |
| Messy names and email | `  daniel ` / `KIM` / `Daniel.Kim@Example.com` | Saved as Daniel / Kim / daniel.kim@example.com ✅ |
| Same person submits again | Email in capitals, new job title | One contact, job title updated, create date unchanged (`"new": false`) ✅ |
| Quotes in the message | `We use HubSpot and want "faster" follow-ups` | Stored correctly after switching to `JSON.stringify` ✅ |
| Line breaks in the message | `Hi,` + Enter + `Can we see pricing?` | Stored as `\r\n`, accepted by HubSpot ✅ |
| Empty optional fields | No role, no message | Contact created ✅ |
| Badly formatted email | `tom.lee@gmail` | Blocked by the form before reaching n8n ✅ |

## What went wrong, and what I learned

**1. The quotes bug.** My first version wrote the JSON body by hand with `"{{ $json.message }}"`. A message containing double quotes ended the JSON string early and made the request invalid. I predicted the failure, confirmed it, and fixed it by building the body with `JSON.stringify`, which escapes quotes (`\"`) and line breaks (`\n`) automatically. Lesson: never paste user input into JSON by hand.

**2. The stale key.** I created a HubSpot service key, accidentally showed it in a screenshot, and rotated it right away (good habit). But I kept copying from a page I hadn't refreshed, so every request used the expired key. That produced four different errors along the way: "Unauthorized", "Any of the listed authentication credentials are missing", "This hapikey doesn't exist" (the retired API-key method), and "Authentication credentials not found". After refreshing and sending the new key as a plain `Authorization: Bearer` header, it worked. Lessons: after rotating a secret, refresh before copying; and when every attempt fails the same way, check the input before blaming the tool.

## Security

- The HubSpot service key has only the 3 scopes it needs: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read` (least privilege).
- The key lives in an n8n credential, never in the workflow file. `LeadFlow.json` only references the credential by name.
- Unused credentials were deleted after testing.

## Run it yourself

1. Install Node.js 20.19–24.x and start n8n: `npx n8n`, then open http://localhost:5678.
2. Import `LeadFlow.json` (Workflow menu → Import from file).
3. In HubSpot (free CRM): Development → Keys → Service Keys → create a key with the 3 scopes above.
4. In n8n, create a **Header Auth** credential: Name `Authorization`, Value `Bearer <your key>`. Select it in the HTTP Request node.
5. Click **Execute**, fill in the form, and check HubSpot → Contacts.

## What I'd add next

- Send **company size** to HubSpot (custom contact property) and add a **lead tier** (e.g. Hot / Warm / Nurture).
- An **error branch** that alerts me if HubSpot rejects a lead, so nothing is lost silently.
- **Email verification** to catch real-looking typos like `gmial.com` (the form only checks the format).
- Job-title cleanup that keeps acronyms (VP, CEO) intact.
- **Next project:** an AI lead qualifier in Python that researches each lead's company with the Claude API, scores fit, explains why, and writes the result back to HubSpot. LeadFlow becomes its front door.

## Tools

n8n (self-hosted, community edition) · HubSpot CRM (free) · HubSpot CRM v3 API · JavaScript expressions · JSON
