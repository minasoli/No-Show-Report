# No-Show-Report
Appointment No-Show Report — Multi-Office Neurology Practice
Full deliverable package for presenting a no-show report proposal to the doctor, built on placeholder data since EHR reporting access hasn't been confirmed yet.
Files
NoShow_Report_Dataset.xlsx — the dataset, structured as a proper star schema: Fact_Appointments (1,700 placeholder appointments) related to Dim_Provider (5 providers across Chandler, Gilbert, and Northern). Includes a Data_Dictionary tab.
DAX_Measures.md — every measure for the report, plus a note on why office and provider-type breakdowns don't need separate measures (filter propagation through the Dim_Provider relationship handles it automatically).
PowerQuery_M.md — the Power Query (M) transformation steps for loading and cleaning the data on import, plus what to check with whoever manages EHR reporting access if you end up pulling directly from the EHR instead of this workbook.
Clinic_NoShow_Report_Mockup.html — the interactive preview. Filter by Office, Provider, or Appointment Type, in any combination. Selecting a provider automatically narrows the appointment-type options to only what that provider actually sees (an NP won't show EEG or EMG, for example), the same way a Power BI slicer would behave once the relationship is built.
Data model
Two tables: Fact_Appointments (one row per scheduled appointment: patient, provider, appointment type, patient type, status, repeat no-show flag) and Dim_Provider (provider name, type — Neurologist or Nurse Practitioner — and home office). Office and ProviderType live on Dim_Provider, not the fact table, which is what makes the automatic filtering behavior work.
What it's built to answer
Where is no-show risk concentrated: which office, which appointment type, which provider
Is the risk different for new vs. established patients
Which patients have a repeat no-show pattern (2+ no-shows), the strongest single risk signal in the data and the best candidate for a prioritized outreach list
What it deliberately doesn't include, and why
Reminder-call effectiveness (reached vs. voicemail, number of attempts) isn't in this report. Right now that's tracked only as a free-text note on the patient chart in the EHR, not a structured field, so there's nothing to reliably count or filter on yet. Worth raising as a separate, small recommendation alongside this report: a structured dropdown (Reached / Voicemail / No Answer) added to the existing call-logging workflow would make that reportable within a few weeks of use.
Note on the data
Every patient, provider, and appointment record in this package is placeholder data, generated to illustrate the report's structure and design. It does not reflect real patients, providers, or scheduling data from a Multi-Office Neurology Practice. Once EHR reporting access is confirmed, this same structure (fact table, dimension table, measures, and queries) is what you'd rebuild against real exported data.
and full-year trend view.
