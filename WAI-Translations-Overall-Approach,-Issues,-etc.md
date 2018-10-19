
<hr>
**IMPORTANT: Updates coming based on input on 19 October. Please check back later today!** 
<hr>

Status: Some issues on this page have proposals that are ready for input now. Other things marked "OPEN" need more thinking before there are proposals. Feel free to comment on anything now, including things marked OPEN.

Comments: If you have simple edits or additions to this info, such as other pros and cons for the options, you can add them to this big unruly page, or use GitHub issues. To provide more input, please:
* check if there is an existing **[GitHub issue](https://github.com/w3c/wai-translations/issues?utf8=%E2%9C%93&q=is%3Aissue)** for your point:
   * if so, add your comment to the existing issue
   * if not, create a [new GitHub issue]( https://github.com/w3c/wai-translations/issues/new)

## On this page:
* [Read this](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#read-this)
* [Users Find Translations ("Discoverability")](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#users-find-translations-discoverability)
   * [On resources](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#on-resource)
   * [List of resources in languages](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#list-of-resources-in-language)
* [Translation info / Disclaimer](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#translation-info--disclaimer)
* [Language of links to other pages](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#language-of-links-to-other-pages)
* [Wrapper vs. just contents](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#wrapper-versus-just-page-content-translated)
* [Lang neg & cookies](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#language-negotiation-and-cookies)
* [Edits to English version](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#edits-to-english-version)
* [GitHub, Markdown, HTML](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#using-github-markdown-html)
* [Comments on translation vs. content]( https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#comments-on-translation-vs-content)
* [Motivation, Recognition](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#motivation-recognition)
* [Instructions to Translators](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#instructions-to-translators)
* [Misc](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#misc)
* [Related info](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#related-info)

<hr/>

## Read This
For background input: **[Guiding users to translated pages](https://www.w3.org/International/questions/qa-site-conneg)**  from W3C Internationalization

See: **[UI mock-up](https://w3c.github.io/wai-translation-playground/people-use-web/)** -- note that pages will have *either* the paragraph starting with "Translation up-to-date with English version." **_or_** "English version updated since this translation:". The mock-up shows both for now.

## Users Find Translations ("Discoverability")

### On resource

Goal: When on a resources, it is very clear to users that there are translations available, and not hard to get a translation.

#### Location options
[GitHub 5: location for list of translations on a page](https://github.com/w3c/wai-translations/issues/5)
* in breadcrumb area _<-- proposed_
   * right aligned _<-- proposed_
      * pro: common location for translation options, more balanced visual design
      * con: less discoverable, esp with screen magnification
   * at end of breadcrumb
      * pro: easier to see
      * con: proximity to breadcrumb probably lower usability, not as balanced visual design
* float right top-aligned with h1
   * con: list of languages would often cause the h1 to wrap more &/or bump the summary box down quite a bit leaving lots of empty space under the h1 
   * con: If use expand/collapse to show list (rather than all languages visible at all times), one perspectives is that it visually and functionally works better in the breadcrumb area

#### List vs. Select

[GitHub 6: how to show translations on a page (list always visible, select expand/collapse, drop-down, etc.)]( https://github.com/w3c/wai-translations/issues/6)

Select to get list: _<-- proposed_
* pro: takes up less space
* con: can't see all languages until interact with control
* con: might not recognize "language" or "translation" as easily as would recognize your language written out
* [i18n's cons to using a select list](https://www.w3.org/International/questions/qa-navigation-select#proscons)

List always visible:
* pro: can see all languages without needing to select anything – your language written out is more attention-catching
* con: could take up a few lines and make the breadcrumb area much bigger(taller) – [example list](https://www.w3.org/International/getting-started/language)

**Select options:**
* button expands/collapses list: [button mockup](https://w3c.github.io/wai-translation-playground/people-use-web/) _<-- proposed_
   * pro: can see all languages when expanded
   * pro: better interaction for usability & accessibility
   * pro: can leave expanded (? Can that be site-wide? :-)
* _[ruled out]_ drop-down box
   * con: more complex interaction for usability & accessibility
   * con: may not see all languages without scrolling list

#### Labelling options
Note in the mockup that the toggle shows and hides the list. Then users click a linked language to select it from the list.

* Select Language<br>Hide Language Selector _<-- in mockup_
* Select Language<br>Hide Languages
* Select Translation<br>Hide Translations
* Show Translations<br>Hide Translations List
* Show Translations<br>Close Translations List
* Languages [just leave wording, not change when list shown]
* Languages: [just leave wording, not change when list shown]
* Translations: [just leave wording, not change when list shown]
* Translations [just leave wording, not change when list shown]
* …_[add other options if you would like them considered]_…

**Please add your perspectives on these options in [GitHub 7: wording on link to show list of translations on a page](https://github.com/w3c/wai-translations/issues/7)**

#### Image options
[GitHub 4: Translations image](https://github.com/w3c/wai-translations/issues/4)

Reminder of goal above: "When on a resources, it is very clear to users that there are translations available".

* ![](https://dsc.cloud/yatil/translation-icon.png) character icons -- something like in [mockup](https://w3c.github.io/wai-translation-playground/people-use-web/) _<-- proposed_
   * pro: similar to [the quai standard language icon](http://www.languageicon.org/)
   * con: not as visually eye-catching as the others _(might be better in WAI-green/teal?)_
* ![](https://www.w3.org/International/icons/world.gif)world map (i18n uses)
   * pro: recognizable
   * con: takes up more space – would be hard to make a short-height one that looked OK
* ![](http://www.w3.org/WAI/images/translations-med-1) series of characters (old WAI site used)
   * pro: short height so doesn't add space
   * con: hard to understand, lot of visual noise
* [other translations icons](https://duckduckgo.com/?q=translations+icons&t=h_&iax=images&ia=images)
* _[ruled out]_![](https://www.w3.org/Style/CSS/w3c-2010/flags) flag cluster (css uses)
   * pro: eye-catching
   * con: maybe too eye-catching, [flags not = languages](https://www.w3.org/International/questions/qa-site-conneg), too tall – could make a short-height one that looked OK but it would be even wider

#### Language list separation options
Note: Current language bold and not underlined.
* slash (/) _<-- proposed_
   * pro: also used in breadcrumb; common for such things; (Eric thinks visually clear, nicely separates individual words so they can be easily read by everyone)
   * (other perspectives in [GitHub 106](https://github.com/w3c/wai-website/issues/106
))
* pipe (|)
   * pro: similar to vertical lines separating items in header nav
   * con: confusion with I and l; very long in screen readers; (Eric thinks hard to read, does not look good)
   * (other perspectives in [GitHub 106](https://github.com/w3c/wai-website/issues/106
))
* no punctuation – [i18n example](https://www.w3.org/International/getting-started/language)
   * indeed maybe not needed since the words and characters are fairly distinct
   * con: makes links very hard to read, is technically inaccessible and not best practice
* comma

#### Examples (not sayin' good or bad)
* [W3C i18n pages](https://www.w3.org/International/articlelist.en.php?changelang=en) has the languages listed in a paragraph with no punctuation between them – on the right visually; after nav and before h1 in code. With world map image.
* [W3C CSS pages](https://www.w3.org/Style/CSS/#translations) has [flags image at the top](https://www.w3.org/Style/CSS/Overview.de.html#language) that links to list at the bottom
* Previous WAI site had an image of multiple language characters ![ ](https://www.w3.org/WAI/images/translations-med-1)

#### Other listing issues

**OPEN:** Consider putting English first in list of languages since it is the definitive version (or not since it's linked in the disclaimer?). Or, would that make it less easy to find since rest of list is ABC order? Maybe both ABC & first?

### List of resources in language

Goal: Users can get a list of WAI resources available in a specific language.

_Proposed:_
* Add "[image] Translations" in site-wide footer.
* On home page, in "Get Resources for…" section, add at bottom.<br/>**OPEN:** Wording options:
   *  [image] Translations
      * pro: simpler wording, common terminology
   * [image] Different languages
      * pro: follows better after "Get Resources for…"

**OPEN:** List only translations or all pages?:<br>_Note: For quite a while there will be very few translations in most languages._
* List only the resources that are translated.
   * Con:…
   * Pro:…
* List all resources -- example: I18N provides a full list of resources in a language with resources that haven't been translated yet in English – e.g., [list with Getting Started pages translated, others not](https://www.w3.org/International/articlelist.ar.php?changelang=ar).
   * Con:…
   * Pro:…

## Translation info / Disclaimer

Goals:
* Caution that it might miss some points.<br>We often carefully nuance the way things are worded. Translations – especially by people not involved in the WG discussions – might miss those nuances. The translation could even unintentionally say the **opposite of what we intend**. Thus, the motivation for a "disclaimer".
* Show if the translation is up-to-date with the English version.
* Given clear credit to the translators and contributors.
* Link to definitive English version.
* [lower priority] Encourage other translations.

**Location:**
* under h1 before summary _<-- proposed_
* _[ruled out]_ in the footer. Con: not visible enough. Want both the fact that it not definitive *and* translator credit at the top.

**_Wording Straw Proposal:_**

See wording straw proposal in **[UI mock-up](https://w3c.github.io/wai-translation-playground/people-use-web/)** <br>**_NOTE_** that pages will have *either* the paragraph starting with "Translation up-to-date with English version." **_or_** "English version updated since this translation:". A page will not have both. The mock-up shows both for now just for review.


GitHub issues:
* [3: Translations disclaimer wording - in Translations Info box](https://github.com/w3c/wai-translations/issues/3)
* [2: Translations thanks and link wording - in Translations Info box](https://github.com/w3c/wai-translations/issues/2)
* [1: Translation up to date or not wording & icons - in Translations Info box](https://github.com/w3c/wai-translations/issues/1)

**Section heading:**
* "About this Translation" – to be translated _<--proposed_
* in code for screen readers etc., not visible _<--proposed_

**Text in box translated or in English?:**
* Translated:  _<-- proposed_
   * pro: understandable to people who know the translated language and not English
   * con: if change text later, have to get all translations updated
*  _[ruled out]_  English:
   * con: not understandable to people who don't know English
   * pro: can easily tweak text later if want

Wording examples (not sayin' good or bad):
* "This is a translation. It is possible that it contains errors or is outdated compared to the English version." (W3C CSS)
* "This document is a volunteer translation. In case of deviations or errors, the current English original should be accepted as authoritative. The W3C owns the copyright on the original as described below." ([W3C i18n](https://www.w3.org/International/getting-started/index))
* "Dear reader of this document - please note that this page is the translation of a W3C text. The original text is protected by copyright, please note the notes in the original document. The rights to the translation itself lie solely with the translator. … No guarantee can be given for any errors in the translation, the only relevant and legitimate document is the English W3C original. (may be an old version) (W3C CSS)
* "This is an Authorized Translation of a W3C document. The publication of this translation followed the steps described in the Policy for W3C Authorized Translations. In case of disputes, the authoritative version of the specification is the original, English document." [W3C Authorized Translations](https://www.w3.org/2005/02/TranslationPolicy#Disclamier)

## Language of links to other pages

[GitHub 8 - Language of links to other pages](https://github.com/w3c/wai-translations/issues/8)

### For WAI pages

Back-end will determine if page is available in that language. _(thanks, Eric!)_
* Pro – will enable better user experience!

Will that require extra code/markup around each link? If so, then
* Con – more complicated code/markup needed in the translation, and thus also more QAing needed

Rendering:
* When the page is available in the language of the translation, use the translated title and don't indicate language.
* When the page is *not* available in the language of the translation, <br>options:
   * Title translated and include in the link "(in English)" in that language, e.g.,<br>"[Quelques utilisateurs du Web (en anglais)](@@) _<--proposed_
   * Title in English and include in the link "(in English)" in that language, e.g.,<br>[Stories of Web Users (en anglais)](@@)

### For non-WAI pages
Most will go to an English version, and a few might go to another language because of language negotiation. OPEN: Therefore, they should not include the language, e.g., not (in English)?

OPEN: Should the links be in English or translated?

## Wrapper versus just page content translated

Considerations:
* If most of the site is not in the language, then it may be more annoying than helpful to have the navigation in that language.
* We probably don't want to **require** the navigation to be translated along with the main content.
* Do we want to focus translators on substantive resources rather than the overview pages? If so, that lends to not translating the top-level navigation.

_Proposed:_
* Navigation (top and left) only translated if the linked page is in that language.
* Do not translate or change footer – either page footer or site footer. (Note: footer can't be pulled from current document because it could be a later updated date than the translation.)
* Date: Leave the date as is in the original footer. (The date of translation is in the translations info box under the h1.)

## Language negotiation and cookies
* Background: [When to use language negotiation](https://www.w3.org/International/questions/qa-when-lang-neg.en)
* Example: W3C i18n pages

_Proposed:_
* Use language negotiation.
* If user selects another language, offer cookie setting like i18n does.

## Edits to English version

[GitHub 9: Edits to English version - process implications](https://github.com/w3c/wai-translations/issues/9)

Many updates to WAI Resources will not be critical. Some might be more important, such as updates to Tutorials and Understanding WCAG docs.

**OPEN** How to handle these?

Example approach for i18n articles:
* if the changes are small editorial tweaks, but involve natural language text, we typically add the new English text to the translations while waiting for translators to provide an update. If no update if forthcoming, the English text may remain there.
* if there are substantive changes we normally add a strong warning at the top of the page and give translators a month to provide an updated translation. If that is not forthcoming, we remove the links to the out of date translation.

Need: Translators need easy way to get notification that there are changes, and see the specific changes, so they can update their translation. Ideally, they would get some advanced notice of changes coming, e.g., when the resources goes to EOWG for final approval.

* Proposal: Translator get e-mail when the resource is updated.
    * **OPEN** How?
       * @@
      * _[ruled out]_  Just have them add GitHub watch list for the English page. Con: Will get all the traffic for all issues. (While some might like that and chose it, for others it will be unnecessary clutter and they will ignore it, and thus miss legitimate notification that English updates are ready for translation updates.)

* Proposal: Changes to English version are in changelog &/or diff.<br/>Note: GitHub diff insufficient (from Shawn's experience).
   * **OPEN:** Discuss details and options.

Need: Users (and translations managers) should be able to see if the translation is up-to-date with the English version.
* Proposal: Translation has date of translation and automated last updated date of English version in the Translation info box under the h1. When out-of-date, also linked to change log &/or diff.

## Using GitHub, Markdown, HTML

[GitHub 11: Using GitHub, Markdown, HTML: translators who can't code](https://github.com/w3c/wai-translations/issues/11)

Some potentially good translators may not be comfortable with GitHub, Markdown, &/or HTML. We don't want that to be a limiting factor.

Ideas:
* For those who want to try/learn -- Provide instructions. Hopefully there are existing ones to point to and we don't need to make our own.
* For those who don't want to mess with it – Will we offer that they can submit the translation in another format (e.g., word processing) and we put it in format on GitHub? Do we have sufficient resources to do it short-term and long-term? It is likely people from EOWG, IG, and other would step up to help with this.

## Comments on translation vs. content

Goal: Comments on the translation itself are separate from comments on the content.

**NOT YET: This section not yet ready for review or comment.**

**Comment instructions options:**
* Commenting info near the bottom, right before ["Help improve this page" box](https://www.w3.org/WAI/people-use-web/#helpimprove). _<-- proposed_<br/>Maybe similar box?
> **Suggestions for translation wording**

> Use these links for comments on the translation wording itself. If you have comments on the content, please use the links under "Help improve this page".

* _[ruled out]_ Commenting info near the top with the Translation info / Disclaimer
   * Con: too cluttering at the top. Too distracting. Hopefully won't be needed much!

_Proposed:_ Create new list public-wai-translations@w3.org &mdash; comments go to translator email with CC to that list… or maybe a separate public-wai-translations-archive@w3.org list?

### Comments are seen by the right people

_[probably not valid with repo set up]_

~~Make sure translator(s) is "Watching" the translations GitHub repo. Translations "manager"(s) (probably Shawn for a while – would be good to have others, too) should watch all translations repos, too.~~

~~If comments come to translations repo that are on the content rather than on the translation:~~
* ~~Create new GitHub issue in the main repo. Assign it to the current editor (if exists), chairs, team contact.~~
* ~~Then can close issue in translations repo with a pointer to where it was moved.~~

## Motivation, Recognition

Goal: Give visible recognition to translators. Motivate people to provide translations!

_Proposed:_
* Include translator's name at top of translation – in the translations info box.
* Use [i18n policy for linking](https://www.w3.org/International/2004/06/translation.en.html#linkingrules)

Consider: Also in list of resources in a language, include the translators name.

(Some perspectives in [Restarting W3C Volunteer Translation Tracking](https://lists.w3.org/Archives/Public/w3c-translators/2018OctDec/0011.html) e-mail thread.)

Other ideas for motivation:
* …

## Instructions to Translators
**OPEN** &mdash; {@@ lots to write up on this … some ideas in [i18n Translation instructions](https://www.w3.org/International/2004/06/translation.en.html) & [CSS Translations](https://www.w3.org/Style/CSS/translating.en.html)}<br>
{@@ Shawn coordinating with Dom to make stuff re-usable/synched with W3C-wide info for /TR/ translations, as much as feasible}

_Proposed:_
* Point to [Translator's checklist](https://www.w3.org/International/2004/06/translation-checklist) - don't duplicate this info
* Include in Learn More / Related info section: [Internationalization techniques: Authoring HTML & CSS](https://www.w3.org/International/techniques/authoring-html.en?open=navigation)


## Misc

…

## Related info
* [Guiding users to translated pages](https://www.w3.org/International/questions/qa-site-conneg)
* [Restarting W3C Volunteer Translation Tracking](https://lists.w3.org/Archives/Public/w3c-translators/2018JulSep/0048.html). It proposes:  based in github, minimal quality reviews, W3C automatically publish it. It is for /TR/ documents (not most WAI pages) for the first phase. We will coordinate to maximize efficiencies now and for possible future integration.
* [i18n Translation instructions](https://www.w3.org/International/2004/06/translation.en.html)
	* [Translator's checklist](https://www.w3.org/International/2004/06/translation-checklist)
* [CSS Translations](https://www.w3.org/Style/CSS/translating.en.html) = instructions to translators
* [WCAG 2 Translations](https://www.w3.org/WAI/standards-guidelines/wcag/translations/)
* [Policy for Authorized W3C Translations](https://www.w3.org/2005/02/TranslationPolicy)
* … {other examples of how translations are handled in UIs, policies, etc.}
