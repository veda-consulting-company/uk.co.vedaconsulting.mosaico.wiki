* (1) The [mosaicomsgtpl](https://github.com/civicrm/org.civicrm.mosaicomsgtpl) extension allows you to use "Mosaico Templates" as CiviCRM "Message Templates". It's based heavily on the techniques from v1.x of this extension.
    * __Pro__: 
        * Versatility - The message templates can be used in many part of CiviCRM, including "Scheduled Reminders", individual/transactional emails, and even the traditional CiviMail UI.
        * Technical Simplicity - The implementation/technology side is fairly thin.
    * __Con__:
        * The user needs to really understand the workflow (Mosaico Template => Message Template => Scheduled Reminder). Otherwise, they're prone to confusion over (a) editing Mosaico content inside CKEditor and (b) how to manage tokens.
* (2) The [trackmailing](https://github.com/deepak-srivastava/uk.co.vedaconsulting.module.trackmailing) extension allows you to trigger CiviMail for each scheduled reminder.
    * __Pro__:
        * Reporting/Statistics - Adds support for tracking opens/bounces/click-throughs of the scheduled reminder.
        * The user always edits content in Mosaico - never in CKEditor.
    * __Con__:
        * The user still needs to understand the workflow ("Mailings" => "Scheduled Reminders") - but it's fewer steps.
    * __Comment__:
        * An incremental way to improve workflow would be to add some more links in the "Scheduled Reminder" page for opening the "New Mailing" / "Edit Mailing" / "View Mailing Stats".
* (3) Update the "Message Template" system to support "template types" (in the same way that mailings do) and propagate that change to everything supporting "Message Template".
    * __Pro__:
        * Workflow - The UI elements for editing Mosaico content would be available in-situ anywhere
    * __Con__:
        * Not implemented.
        * Expensive to implement. Would probably require a large funder/MIH.
