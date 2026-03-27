# Google Drive Document Maintenance Workflow

## Step 1: Establish Ownership
- Every document has a named owner.
- Owner is responsible for accuracy and updates.
- Record owner in the document header and in the central index.

## Step 2: Maintain a Central Index
- A single Google Sheet tracks all governed documents.
- Columns: Document Name, Drive Link, Owner, Last Reviewed, Next Review Date, Status (Current / Needs Review / Archived).

## Step 3: Set Review Frequency
- Assign a review cycle to each document at creation: monthly, quarterly, or annual.
- Owner sets a recurring Google Calendar reminder tied to the Next Review Date.

## Step 4: Conduct Review
- Owner opens the document and checks for accuracy.
- If no changes needed: update "Last Reviewed" date and confirm status as Current.
- If changes needed: make edits, increment version in the header, update the index.

## Step 5: Archive or Delete
- If a document is no longer needed, move it to an "Archive" folder in Drive.
- Update the index status to Archived. Do not delete unless explicitly approved.

## Step 6: Periodic Index Audit
- Quarterly, the team lead reviews the index for overdue documents.
- Flag any document where Next Review Date has passed without update.
- Follow up with owner directly.