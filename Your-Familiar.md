![Pip in the Den: the room, its bond and its stats](images/familiar-den.png)

Your Familiar is a small pixel companion that lives in the **Den**, the bug icon in the left rail. It hatches from a cocoon, keeps you company while you play, and can build plugins for you when you ask. It is optional: nothing about it runs until you hatch it, and you can turn it off at any time.

It needs a connection whose model can call tools. You pick that model when you hatch it.

## Hatching

Open the Den to hatch it. You pick the model it runs on and what it may do, then choose one of the pixel pets that ship with Orbweaver or draw your own. Talking with it needs no permission, and anything it proposes still waits for your approval.

![Hatching: its model and what it may do](images/familiar-hatch.png)

**Draw your own** needs an image model as well. Describe your Familiar, or write the four lines it is drawn from, and your image model draws every pose of a full animated sprite sheet: idle, running, waving, jumping and the rest. Every picture is drawn by your own model on your own connection and belongs to you.

## Looking after it

The Familiar panel shows its room, its personality, its **bond** and five **stats**. **Give a treat** and **Play** grow the bond. Each stat says what grows it:

- **Lore** grows when a build lands or you approve a plugin.
- **Wit** grows when you talk with your Familiar.
- **Warmth** grows with each treat and each memory you keep.
- **Mischief** grows when you play with it.
- **Focus** grows when a build starts or fails.

Growth is flavor: nothing in the app is locked behind it. Your Familiar reacts with a short line when something happens, and its last lines stay in the panel. The **⋯** menu mutes those reactions or changes your Familiar.

On a phone, the Den shows the room at the top of the list.

![The Den on a phone](images/familiar-den-phone.png)

## Talking and building

The Den's list has two kinds of entry:

- **Chat with your familiar** is for talking. Ask how something in the app works. It builds nothing here.
- **Start a session** gives it a workspace where it builds a plugin from what you describe. **Fork a plugin** starts from one you already have.

In a session your Familiar writes the plugin, checks it and builds it inside a locked-down sandbox with no network. You can watch its console and see every change it made. A session keeps its history, so you can go back to any earlier version.

## Nothing happens until you approve it

Your Familiar can propose a plugin, an automation rule, a model connection or a settings change. Each proposal waits in the Den until you choose **Apply** or turn it down.

The approval card is built from the change itself, not from your Familiar's description of it. A rule shows its trigger, where it runs and every action it takes. Any action that spends a model call or runs plugin code gets its own warning line, and a plugin that was never test-run says so. What your Familiar says about the change appears separately, under **Your familiar says**.

An upgrade names the installed plugin it would replace. A plugin that tries to take over another plugin's place under a different name is refused.

## What it may do

![Familiar settings: what your familiar may do](images/familiar-settings.png)

**Settings → Familiar** holds everything else: on or off, personality, context size, memory, reactions and sleep. **What your familiar may do** lists each permission in plain words:

- **Write in its workspace** and **Check and build** let it work in a session.
- **Run and test what it builds** lets it try the plugin before you see it. A test run may read your own data and send it to your Familiar's model provider, the one you picked when it hatched. If that is a cloud model and your chats run on a local one, untick it.
- **Propose rules and connections** and **Propose settings changes** let it put drafts in front of you. Nothing is applied until you approve it.

Changes to permissions take effect when you save.

## Memory

With memory on, your Familiar keeps short facts about your work after a session finishes. Each fact waits for you to keep it or drop it on the **Memories** tab. With memory off it learns nothing new.

## Backups

Your Familiar, its pet, bond, memories, drafts, chat and sessions are part of your backup. Restoring onto another install brings it back. Facts from a different Familiar come back waiting for you to keep them again.

## Deleting it

**Settings → Familiar → Delete your familiar** removes it with its sessions, memories and drawings. A new one can hatch afterwards.
