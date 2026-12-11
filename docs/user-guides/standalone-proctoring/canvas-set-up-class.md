---
title: "Set up a classroom from Canvas"
description: "Start from a Canvas module, configure the classroom in Examina, publish the learner link, and check what learners see."
---

# Set up a classroom from Canvas

Create an Examina classroom from the Canvas module where learners will find it. This example adds **North classroom** to **Client Communication Workshop** after two coursework pages. Set up a separate link for **South classroom** if both rooms will use the same course.

## Before you start

- In Canvas, use a teaching account with permission to manage the destination module and publish its items.
- In Examina, use a verified Root or Administrator account eligible to manage standalone classrooms in the organization that owns the active Canvas registration. Keep that account signed in, or have it ready when Examina opens in a new tab.
- Ask your LMS administrator to confirm the existing [Canvas LTI 1.3 integration](../../integrations/canvas-lms.md) includes the module-menu Deep Linking placement for Examina classrooms, opens learner links in a new window, and shares learner names. For course roll call, enable Names and Roles Provisioning Services (NRPS) in the Canvas tool and Examina registration.

Select a screenshot to open it at full size. The Canvas screenshots use a local Canvas course, with an example item prepared for the publication steps. The Examina screenshots show the application screens with fictional setup data. The placement label is configured in Canvas and appears in English in this example.

## 1. Start from the destination module in Canvas

Open the course from **Courses**, then select **Modules** in the course navigation. Find **Responding to a client**, which already includes **Read the client brief** and **Prepare a response**.

[![Canvas Courses menu showing Client Communication Workshop](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)](../../assets/images/standalone-proctoring/canvas/01-canvas-courses.webp)

[![Canvas Modules showing the client brief, response preparation, and the module options button](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)](../../assets/images/standalone-proctoring/canvas/02-canvas-modules.webp)

Open the module’s three-dot menu. If Canvas groups tool placements under **External Apps...**, choose that entry to open the app list.

[![Canvas module menu with the External Apps entry](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)](../../assets/images/standalone-proctoring/canvas/02b-canvas-module-options.webp)

Choose **Create Examina classroom**. Your Canvas administrator may have set a different name for this placement. If it is missing, ask them to check the classroom placement and the app’s availability for the course.

[![Canvas module options menu showing the Examina classroom placement](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)](../../assets/images/standalone-proctoring/canvas/03-canvas-placement.webp)

## 2. Open Examina with the authorized account

Choose **Open classroom setup** in the Examina picker. It opens a new tab. Keep the Canvas picker open while you work there.

[![Examina picker with Open classroom setup and instructions to keep the window open](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)](../../assets/images/standalone-proctoring/canvas/04-examina-picker.webp)

[![Examina picker waiting for setup to finish in the new tab](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)](../../assets/images/standalone-proctoring/canvas/05-examina-waiting.webp)

If Examina asks you to sign in, use the authorized account in the organization that owns the registration. If access is denied, check that account and organization, then reopen the placement from the destination module.

[![Examina sign-in form for the administrator’s organization account](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)](../../assets/images/standalone-proctoring/canvas/05b-examina-admin-sign-in.webp)

## 3. Set the schedule, requirements, and supervision

In **Class details**, enter the **Classroom name**, **Starts**, **Ends**, and **Time zone**. Choose the time zone the class will use. Invitations and reports show the class in that zone.

Under **Classroom settings**, apply the agreed camera, screen sharing, and Rightful identity requirements. Leave the external activity URL blank for a classroom with no separate activity.

[![Examina form with the classroom name, schedule, time zone, and classroom settings](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)](../../assets/images/standalone-proctoring/canvas/06-examina-details-settings.webp)

If available, check **Participation review policy**, **Grading rubric**, and **Classroom invigilators**. Apply the organization’s rules and choose the people who will supervise the room in Examina. Teaching access is handled through a separate instructor invitation. If using **Classroom templates**, choose **Apply template** before reviewing the settings for this room.

[![Examina form with participation review, rubric, and classroom invigilators](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)](../../assets/images/standalone-proctoring/canvas/07-examina-review-staff.webp)

Choose **Create classroom and add link**. Wait for the ready message.

[![Examina form with Create classroom and add link](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)](../../assets/images/standalone-proctoring/canvas/08-examina-submit.webp)

[![Examina ready message directing the administrator back to the course](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)](../../assets/images/standalone-proctoring/canvas/09-examina-ready.webp)

If Examina offers **Retry classroom setup**, use it in the same tab. Examina keeps the saved class while retrying preparation.

[![Examina retry screen with the Retry classroom setup button](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)](../../assets/images/standalone-proctoring/canvas/14-examina-retry.webp)

## 4. Check the returned item and publish it in Canvas

Return to the original Canvas tab. The picker returns the link to the module you started from. Confirm that the new item has the intended classroom name. If it is missing, check the original picker and refresh **Modules** before starting setup again.

Use the publish control next to the classroom item. Confirm the item is published, then verify that the containing module and the course are published and available to the intended learners. The classroom link is ungraded by default.

[![Unpublished example classroom item and its Canvas publish control](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)](../../assets/images/standalone-proctoring/canvas/10-canvas-unpublished.webp)

[![Same Canvas classroom item marked as published](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)](../../assets/images/standalone-proctoring/canvas/11-canvas-published.webp)

## 5. Verify the learner entry

In a separate browser session with an enrolled test learner, open the course and go to **Modules**. Select the classroom item. If Canvas prompts you, choose **Load North classroom in a new window**. Then confirm the classroom name and time shown in Examina. Depending on the room’s settings, the learner will see consent, identity, or device checks before joining.

If Examina opens in another language, use the language selector at the bottom of the page.

[![Canvas Modules as an enrolled learner with the published classroom link](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)](../../assets/images/standalone-proctoring/canvas/12-canvas-learner.webp)

[![Published classroom link in a learner’s mobile browser](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/13-canvas-learner-mobile.webp)

[![Canvas learner launch page with Load North classroom in a new window](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)](../../assets/images/standalone-proctoring/canvas/15-canvas-learner-launch.webp)

[![Examina learner entry showing the classroom name, time, and consent step](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)](../../assets/images/standalone-proctoring/canvas/16-examina-learner-entry.webp)

[![Examina learner entry in a mobile browser with the classroom name and consent step](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)](../../assets/images/standalone-proctoring/canvas/17-examina-learner-mobile.webp)

If the item is missing, check the course, module, and item publication, the learner’s enrollment, and any module restrictions. If the item is visible but opens the wrong room or fails to launch, ask the LMS administrator to check the course and registration binding.

[See the learner’s joining and identity steps](rightful-join-class.md).

[Set the expected learners for each Canvas classroom](set-room-rosters.md) · [Browse the standalone proctoring guides](index.md)

[Create a classroom directly in Examina](create-first-class.md).
