> This guide is also applicable to the Content Manager > Assets screen too.

# Symptom

In **Content Manger > Mods**:

* there are no mods listed, or
* a recently subscribed mod isn't listed

# Cause

This bug is _not_ caused by TM:PE.

It is likely a temporary workshop error or problem with another mod.

# Solution

* You need Steam to be in **online mode** for mods to work; they disappear in [offline mode](https://support.steampowered.com/kb_article.php?ref=3160-agcb-2555)
* If you use the [Vanilla Tree Remover](https://steamcommunity.com/sharedfiles/filedetails/?id=877950833) mod, try disabling it, then restart the game.
* In **Content Manager > Mods**, press **F5** to refresh the page - this often solves the issue.
* Remove the `--noWorkshop` or `--disableMods` [launch parameters](https://steamcommunity.com/sharedfiles/filedetails/?id=466981085)
* Exit the game and reload, that sometimes fixes it...
    * Depending on Steam settings (or server issues), subscribed items might not download while the game is running
    * Disabling mods such as [Less Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=812107110), [Skip Intro](https://steamcommunity.com/sharedfiles/filedetails/?id=1665106193) or [NoIntro](https://steamcommunity.com/sharedfiles/filedetails/?id=1675213439) might also help in rare cases
* [Refresh Steam Files](https://support.steampowered.com/kb_article.php?ref=3134-TIAL-4638) then [Verify Game Cache](https://support.steampowered.com/kb_article.php?ref=2037-QEUH-3335)

# Fixed?

If problems persist, probably best to ask the internet.

Other issues? See: [[Troubleshooting]]