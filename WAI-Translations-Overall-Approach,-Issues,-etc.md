_(Later Shawn will create separate GitHub issues for things we want to discuss in that way. For now, feel free to add info to this page.)_

## UI Straw Proposal

**[UI mock-up](https://yatil.github.io/wai-people-use-web/people-use-web/)** pending tweaks to match below

**On pages with translations**, in breadcrumb area, right-aligned:
> {image} Select Language [+]

When selected, displays languages &mdash; no separating character, underlined, with current language bold.

**On translated page**, in box under h1:

> This volunteer translation might not reflect the intentions of the [English original](@@).

> [checkmark icon] Status: Translation is of the latest English version. Translation last updated [dd-month-yyyy].

**_or_**

> [icon] **Status: English version updated since this translation. [Change log/Diff](@@)**.<br/>English version last updated: [dd-month-yyyy]. Translation last updated: [dd-month-yyyy].

> **Translator:** [Name], [Organization]. Contributors: [Name] Reviewers: [Name].<br/>
WAI thanks translators, and welcomes other [translations](@@).

<hr/>

## Details on this page:
* [Read this](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#read-this)
* [Finding Translations](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#finding-translations)
   * [On resources](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#on-resource)
   * [List of resources in languages](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#list-of-resources-in-language)
* [Translation info / Disclaimer](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#translation-info--disclaimer)
* [Wrapper vs. just contents](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#wrapper-versus-just-page-content-translated)
* [Lang neg & cookies](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#language-negotiation-and-cookies)
* [Edits to English version](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#edits-to-english-version)
* [GitHub, Markdown, HTML](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#using-github-markdown-html)
* [Comments on translation vs. content]( https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#comments-on-translation-vs-content)
* [Motivation, Recognition](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#motivation-recognition)
* [Misc](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-etc#misc)
* [Related info](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#related-info)

<hr/>

## Read This
**[Guiding users to translated pages](https://www.w3.org/International/questions/qa-site-conneg)**  from W3C Internationalization

## Finding Translations

### On resource

Goal: When on a resources, it is very clear to users that there are translation available (and not hard to get a translation).

**Location options:**
* in breadcrumb area _<-- proposed_
   * right aligned
      * pro: prettier
      * con: less discoverable, esp with screen magnification
   * at end of breadcrumb
      * pro: easier to see
      * con: not as pretty
* float right top-aligned with h1

**List vs. Select:**

Select to get list: _<-- proposed_
* pro: takes up less space
* con: can't see all languages until interact with control

List always visible:
* pro: can see all languages without needing to select anything
* con: takes up more space – [example list](https://www.w3.org/International/getting-started/language)

**Select options:**
* button expands list: [button mockup](https://yatil.github.io/wai-people-use-web/people-use-web/) _<-- proposed_
   * pro: can see all languages when expanded
   * pro: better interaction for usability & accessibility
   * pro: can leave expanded (? Can that be site-wide? :-)
* _[ruled out]_ drop-down box
   * con: more complex interaction for usability & accessibility
   * con: may not see all languages without scrolling list

**Wording options:**
* "Translations", "Translations:", "Select Translation"
* "Select Language", "Languages:"

**Image options:**
* character icons -- something like in [mockup](https://yatil.github.io/wai-people-use-web/people-use-web/) _<-- proposed_
   * pro: similar to @@ convention
* world map (i18n uses) ![](https://www.w3.org/International/icons/world.gif)
   * pro: recognizable
   * con: takes up more space – would be hard to make a short height one that looked OK
* series of characters (old WAI site used) ![](http://www.w3.org/WAI/images/translations-med-1)
* flag cluster (css uses) ![](https://www.w3.org/Style/CSS/w3c-2010/flags)
* [other translations icons](https://duckduckgo.com/?q=translations+icons&t=h_&iax=images&ia=images)

**Language list separation options** (if not in drop-down):
* pipe (|) _<-- proposed_
   * pro: similar to vertical lines separating items in header nav
* no punctuation – [i18n example](https://www.w3.org/International/getting-started/language)
   * indeed maybe non needed since the words and characters are fairly distinct
* slash (/)
* comma

Examples (not sayin' good or bad): 
* [W3C i18n pages](https://www.w3.org/International/articlelist.en.php?changelang=en) has the languages listed in a paragraph with no punctuation between them – on the right visually; after nav and before h1 in code. With world map image.
* [W3C CSS pages](https://www.w3.org/Style/CSS/#translations) has [flags image at the top](https://www.w3.org/Style/CSS/Overview.de.html#language) that links to list at the bottom
* Previous WAI site had an image of multiple language characters ![ ](https://www.w3.org/WAI/images/translations-med-1)

Note: Consider putting English first in list of languages since it is the definitive version (or not if it is linked in the disclaimer?). Or, would that make it less easy to find since rest of list is ABC order? Maybe both ABC & first?

### List of resources in language

Goal: Users can get a list of WAI resources available in a specific language.

Proposed:
* On home page, in "Get Resources for…" section, add at bottom [world map image] "Translations". ("Different languages" follows better after "Get Resources for"; however, probably better to use more common "Translations".) Probably include the translations image that we settle on.
* Add "Translations" to site footer, probably with image, too.

Any other to make them easier to find:
* …

List only translations or all pages?:
* List only the resources that are translated.
   * Con:…Pro:…
* List all resources -- example: I18N provides a full list of resources in a language with resources that haven't been translated yet in English – e.g., [list with Getting Started pages translated, others not](https://www.w3.org/International/articlelist.ar.php?changelang=ar).
   * Con:…Pro:…

## Translation info / Disclaimer

**Location:**
* under h1 before summary _<-- proposed_
* _[ruled out]_ in the footer. Con: not visible enough. Want both the fact that it not definitive *and* translator credit at the top.

[Wording straw proposal at top of this page](https://github.com/w3c/wai-translations/wiki/WAI-Translations-Overall-Approach,-Issues,-Etc#straw-proposal)

Wording examples (not sayin' good or bad):
* "This is a translation. It is possible that it contains errors or is outdated compared to the English version." (W3C CSS)
* "This document is a volunteer translation. In case of deviations or errors, the current English original should be accepted as authoritative. The W3C owns the copyright on the original as described below." ([W3C i18n](https://www.w3.org/International/getting-started/index))
* "Dear reader of this document - please note that this page is the translation of a W3C text. The original text is protected by copyright, please note the notes in the original document. The rights to the translation itself lie solely with the translator. … No guarantee can be given for any errors in the translation, the only relevant and legitimate document is the English W3C original. (may be an old version) (W3C CSS)
* "This is an Authorized Translation of a W3C document. The publication of this translation followed the steps described in the Policy for W3C Authorized Translations. In case of disputes, the authoritative version of the specification is the original, English document." [W3C Authorized Translations](https://www.w3.org/2005/02/TranslationPolicy#Disclamier)

Note: Link "English" to the English version.

## Wrapper versus just page content translated

Considerations:
* We probably don't want to **require** the navigation to be translated along with the main content.
* If most of the site is not in the language, then it may be more annoying than helpful to have the navigation in that language.
* Do we want to focus translators on substantive resources rather than the overview pages? If so, that lends to not translating the top-level navigation.

Proposed:
* Navigation (top and left) only translated if the linked page is in that language.
* Do not translate footer – either page footer or site footer.
* Date: Leave the date as is in the footer. (The date of translation and last updated date of English version is on the translations info box under the h1.)

## Language negotiation and cookies
* Background: [When to use language negotiation](https://www.w3.org/International/questions/qa-when-lang-neg.en)
* Example: W3C i18n pages

Proposed:
* Use language negotiation.
* If user selects another language, offer cookie setting like i18n does.

## Edits to English version

Need: Translators need easy way to get notification that there are changes, and see the specific changes, so they can update their translation.
* Proposal: Translator get e-mail when the resource is updated.
    * How?
      * OPEN
      * _[ruled out]_  Just have them add GitHub watch list for the English page. Con: Will get all the traffic for all issues.
* Proposal: Changes to English version are in changelog &/or diff.<br/>Note: GitHub diff insufficient (from Shawn's experience).
   * OPEN: Discuss details and options.

Need: Users (and translations managers) should be able to see if the translation is up-to-date with the English version.
* Proposal: Translation has date of translation and automated last updated date of English version _(give Eric something to figure out ;-)_ &mdash; in the Translation info box under the h1. 

## Using GitHub, Markdown, HTML

Some potentially good translators may not be comfortable with GitHub, Markdown, &/or HTML. We don't want that to be a limiting factor.

Ideas:
* For those who want to try/learn -- Provide instructions. Hopefully there are existing ones to point to and we don't need to make our own.
* For those who don't want to mess with it – Will we offer that they can submit the translation in another format (e.g., word processing) and we put it in format on GitHub? Do we have sufficient resources to do it short-term and long-term? It is likely people from EOWG, IG, and other would step up to help with this.

## Comments on translation vs. content

Goal: Comments on the translation itself are separate from comments on the content.

**Comment instructions options:**
* Commenting info near the bottom, right before ["Help improve this page" box](https://www.w3.org/WAI/people-use-web/#helpimprove). _<-- proposed_<br/>Maybe similar box?
> **Suggestions for translation wording**

> Use these links for comments on the translation wording itself. If you have comments on the content, please use the links under "Help improve this page".

* _[ruled out]_ Commenting info near the top with the Translation info / Disclaimer
   * Con: too cluttering at the top. Too distracting. Hopefully won't be needed much!

Proposed: Create new list public-wai-translations@w3.org &mdash; comments go to translator email with CC to that list… or maybe a separate public-wai-translations-archive@w3.org list?

Note: Make sure translator is "Watching" the GitHub repo. Help them know what to do if comments come in on the content rather than the translation.

## Motivation, Recognition

Goal: Give visible recognition to translators. Motivate people to provide translations!

Proposed:
* Include translator's name at top of translation.
* Use [i18n policy for linking](https://www.w3.org/International/2004/06/translation.en.html#linkingrules)

Consider: Also in list of resources in a language, include the translators name.

(Some perspectives in [Restarting W3C Volunteer Translation Tracking](https://lists.w3.org/Archives/Public/w3c-translators/2018OctDec/0011.html) e-mail thread.)

Other ideas for motivation:
* …

## Instructions to Translators

{@@ lots more to do/say on this … some ideas in [i18n Translation instructions](https://www.w3.org/International/2004/06/translation.en.html) & [CSS Translations](https://www.w3.org/Style/CSS/translating.en.html)}

{@@ Shawn coordinate with Dom to make stuff re-usable/synched with W3C-wide info for /TR/ translations}

Proposed:
* Point to [Translator's checklist](https://www.w3.org/International/2004/06/translation-checklist) - don't duplicate this info

## Misc

…

## Related info
* **Read this!: [Guiding users to translated pages](https://www.w3.org/International/questions/qa-site-conneg)**
* [Restarting W3C Volunteer Translation Tracking](https://lists.w3.org/Archives/Public/w3c-translators/2018JulSep/0048.html). It proposes:  based in github, minimal quality reviews, W3C automatically publish it. It is for /TR/ documents (not most WAI pages) for the first phase. We will coordinate to maximize efficiencies now and for possible future integration.
* [i18n Translation instructions](https://www.w3.org/International/2004/06/translation.en.html)
	* [Translator's checklist](https://www.w3.org/International/2004/06/translation-checklist)
* [CSS Translations](https://www.w3.org/Style/CSS/translating.en.html) = instructions to translators
* [WCAG 2 Translations](https://www.w3.org/WAI/standards-guidelines/wcag/translations/)
* [Policy for Authorized W3C Translations](https://www.w3.org/2005/02/TranslationPolicy)
* … {other examples of how translations are handled in UIs, policies, etc.}

