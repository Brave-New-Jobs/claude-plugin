# Setting up BraveNewJobs in Claude

You need a Claude **Pro, Max, Team or Enterprise** plan. Setup is one file and
one upload.

---

## Install the plugin

1. Download **`bnj-employer.zip`**. Keep it zipped.
2. In Claude, open **Customize** in the left sidebar.
   _In Cowork, open the **Cowork** tab first, then Customize._
3. Go to the **Plugins** tab.
4. Choose the option to **upload a custom plugin file** and pick the zip.
5. When it asks you to sign in to BraveNewJobs, do it, and approve the access.

That is everything at once — the BraveNewJobs connection and both skills (hiring
and Odoo).

---

## Check it worked

Start a new chat and ask:

> Is our Odoo connected, and what is waiting to sync?

You should get your company's name back, when the sync last ran, and a count of
jobs and applications not yet on the other side. If Claude says it has no such
tool, the sign-in did not finish — open **Customize → Plugins** and check
BraveNewJobs shows as connected.

---

## What you can now do

Five things, all in plain conversation. You never have to name a tool.

| Ask for                                                 | What happens                                                                                                                 |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| _"Is our Odoo connected, and what is waiting to sync?"_ | Reports the connection, when it last ran, and how many jobs and applications are not yet on the other side. Changes nothing. |
| _"Bring our Odoo jobs into BNJ."_                       | Creates the job positions BNJ does not have, **as drafts**, with their recruitment stages as the BNJ pipeline.               |
| _"Bring our Odoo applications into BNJ."_               | Creates the applications and the candidates behind them. Do the jobs first — an application needs its job to exist in BNJ.   |
| _"Put this job in our Odoo."_                           | Creates one BNJ job in Odoo, if it is not there already.                                                                     |
| _"Send this application to Odoo."_                      | Creates one BNJ application in Odoo, if it is not there already.                                                             |

Add _"show me what that would create first"_ to any of them for a preview that
writes nothing. Every real run ends with a plain report: what was created, what
was already there, and what was skipped and why. Nothing is skipped silently.

Large histories arrive in batches — Claude will tell you when more remain and
offer to carry on.

### What comes across

Jobs bring their title, description, department, employment type, location,
deadline and stages. Applications bring the stage, when the person applied, their
salary expectation, and — for anyone refused or archived in Odoo — the rejection
with **your own reason and date**, not the date of the import. Candidates bring
name, email, phone, LinkedIn and city, matched on email so one person applying to
four roles stays one person. Custom fields come across as labelled notes, both
the Studio kind and Properties.

### What it never does

Never publishes a job. Never emails anyone. Never runs AI scoring on an imported
application. Never gives an imported candidate a login. Never deletes anything on
either side. Never runs on a schedule — only when you ask.

### The one thing to know before you start

**The sync only ever creates what is missing. It never changes a record that
already exists on the other side.** An edit made after a record has synced does
not travel — in either direction. That is what stops two systems overwriting each
other's work, and it means you decide which platform owns a given record. Your
BNJ contact can walk you through what that means for your setup.

---

## If something does not work

| What you see                                       | What it means                                                                                             |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| "Odoo is not connected for this company"           | Connect Odoo under **Integrations** in the BNJ dashboard. Separate from the plugin sign-in.               |
| "Integrations are not switched on"                 | Ask BNJ support to enable them for your account.                                                          |
| Claude can see jobs but cannot import applications | The connection needs the applications permission. Disconnect and reconnect BraveNewJobs to grant it.      |
| No **Plugins** tab, or the zip upload is refused   | Plugin upload is not available on every plan and app version yet. Ask your BNJ contact.                   |
| Your company restricts what can be installed       | On Team and Enterprise an administrator can limit plugins and connectors. Ask them to allow BraveNewJobs. |

Anything else: **hello-bnj@bravenewjobs.com**.
