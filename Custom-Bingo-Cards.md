This page explains how to use the `/bingo creator` command to create your own cards inside of the plugin.

To open the card editor, use the command `/bingo creator`, this will open a screen with 2 options: Edit cards or Edit lists.

#### Breakdown:
- A card is made up 1 or multiple lists.
- When the card gets generated, it will use tasks from all of it's lists, respecting the amount of tasks specified by each list.
- The distribution can be configured in the by clicking on the Edit Cards button and then selecting the list to edit.
- Tasks can be added to a list using the Edit lists button.
- A List can contain any amount of items, advancements and statistics and can the categories can even combined in a single list.

#### Explanation:
Each custom card is made up of at least 1 list. It is also possible to add multiple lists to a single card, which is how the default card works.
The benefit is that the rarity of a task appearing on the card is tied to the list.

The easiest example would be the default card.
The default card has 3 lists: `default_items`, `default_advancements`, `default_statistics`.
You may have noticed that using the default card, the amount of tasks pulled from each list is not the same.
When editing a card, the amount of times a task will be pulled from each list to appear on the card can be configured.
This number is also respected in the hot-swap gamemode, where it takes tasks from each list with the frequency specified.

In the case of the default card, the list `default_advancements` adds 3 to 6 tasks to the card in total.
Since the `default_items` list adds 1 to 25 (full card) tasks, this means that without statistics, there will be at least 3 advancements on the card every time, and the rest will be normal item tasks.

This system can be used to create lists such as all colored blocks, where you can add up to some amount of tasks from that list to the card. This results in less variance in each card generated, which might be what you want.

A Card only containing lists that up to the available spaces on a card (25 or 9 depending on the card size), will use all tasks specified.