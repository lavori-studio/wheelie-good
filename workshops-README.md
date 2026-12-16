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
2. In the **Google Form**, add the class as a choice under "Which workshop do you want to sign up for?" (or reuse an existing choice).
3. In **part 2**, add an `<option>` to the Workshop dropdown. Its `value="…"` must match the Google Form choice **exactly**, letter for letter. Otherwise Google rejects the sign-up and you won't see an error. The text between the tags is what visitors see, and it can include the dates.
4. In part 1, set the class's Sign Up button `data-workshop="…"` to that same value.
5. When a class is over, delete its card and option.

## Google Form connection (already set up)

Sign-ups go to the shop's Google Form, which saves them to a linked Google Sheet. If the form is ever rebuilt:

1. The current form's questions, in order: Workshop (multiple choice), Name, Phone, Email, Notes (paragraph). Name, Phone and Email are short answer. Each question has an `entry.NUMBER` code, and the page sends each field to its code.
2. In **Settings → Responses**, set "Collect email addresses" to **Do not collect**, and turn **off** "Restrict to users in your organization". Otherwise, sign-ups fail without showing an error.
3. In the form's ⋮ menu, choose **Pre-fill form**, fill in all 5 boxes, and click **Get link**.
4. In part 2, put the long ID that follows `/forms/d/e/` into the form's `action="…"`, and put each `entry.NUMBER` from the link into the matching `name="…"`.
