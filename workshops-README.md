# Workshops page

The workshops page comes in **two files**, because one file is too long for a single Lightspeed embed.

| File | What's in it | Where it goes |
|---|---|---|
| `embed-workshops-1-classes.html` | Heading, intro, and the class cards | First embed on the page |
| `embed-workshops-2-signup.html` | "Good to know" FAQ, sign-up form, footer | Second embed, directly below the first |

Paste each file's full contents into its own embed. Both need their own `<style>` block, so keep the whole file.

## Adding or removing a class

1. In **part 1**, copy one `<li class="wgb-ws">…</li>` block (including its `<details>` section) and edit it.
   - List every session in the class's "When" box, and update its heading ("Meets once", "Meets twice", "Meets 6 times").
   - Set the Sign Up button's `data-workshop="…"` to the exact text of the dropdown option in step 2.
2. In **part 2**, add a matching `<option>` to the Workshop dropdown in the form.
3. When a class is over, delete both.

## Google Form connection (already set up)

Sign-ups go to the shop's Google Form, which saves them to a linked Google Sheet. If the form is ever rebuilt:

1. Create a Google Form with these questions, in this order: Workshop, Name, Email, Phone, Notes. Make Notes a "Paragraph" question and all the others "Short answer".
2. In **Settings → Responses**, set "Collect email addresses" to **Do not collect**, and turn **off** "Restrict to users in your organization". Otherwise, sign-ups fail without showing an error.
3. In the form's ⋮ menu, choose **Pre-fill form**, fill in all 5 boxes, and click **Get link**.
4. In part 2, put the long ID that follows `/forms/d/e/` into the form's `action="…"`, and put each `entry.NUMBER` from the link into the matching `name="…"`.
