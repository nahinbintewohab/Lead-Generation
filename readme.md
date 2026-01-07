# Lead Generation Workflow - n8n
This n8n workflow automates the process of finding contract job opportunities on LinkedIn, scraping company information, extracting contact emails, and storing the data in Google Sheets.

## Workflow Description
The workflow performs the following steps:
1. **Form Submission**: User submits a form with job role and location
2. **LinkedIn Job Search**: Scrapes LinkedIn for relevant contract positions
3. **Company Data Extraction**: Retrieves detailed company information
4. **Email Discovery**: Extracts email addresses from company websites
5. **Data Storage**: Saves all information to Google Sheets

---

## Workflow Nodes

### 1. **On form submission** (Form Trigger)
- **Type**: Form Trigger
- **Purpose**: Collects user input to initiate the workflow
- **Fields**:
  - `Role`: Job title or position to search for
  - `Location`: Geographic location for job search

### 2. **Run an Actor and get dataset** (LinkedIn Jobs Scraper)
- **Type**: Apify Integration
- **Actor**: LinkedIn Jobs Scraper (bebity/linkedin-jobs-scraper)
- **Purpose**: Searches LinkedIn for contract jobs matching the criteria
- **Configuration**:
  - Title: From form input (Role)
  - Location: From form input (Location)
  - Contract Type: "C" (Contract)
  - Rows: 10 results
  - Proxy: Apify Residential Proxy

### 3. **Limit**
- **Type**: Limit Node
- **Purpose**: Controls the number of job listings to process

### 4. **Loop Over Items** (Split in Batches)
- **Type**: Split in Batches
- **Purpose**: Processes jobs in batches of 10
- **Batch Size**: 10 items

### 5. **Run an Actor and get dataset1** (LinkedIn Company Scraper)
- **Type**: Apify Integration
- **Actor**: LinkedIn Company Scraper (emastra/linkedin-company-scraper)
- **Purpose**: Extracts detailed company information from LinkedIn
- **Input**: Company URL from job listing

### 6. **Edit Fields**
- **Type**: Set Node
- **Purpose**: Formats company website URL
- **Action**: Ensures URL has proper protocol (adds 'https://' if missing)

### 7. **HTTP Request**
- **Type**: HTTP Request
- **Purpose**: Fetches the HTML content of company website
- **URL**: Fixed website URL from previous step

### 8. **Code in JavaScript**
- **Type**: Code Node
- **Purpose**: Extracts email addresses from website HTML
- **Functionality**:
  - Uses regex pattern to find email addresses
  - Removes duplicate emails
  - Returns unique email list with company name

### 9. **Append or update row in sheet** (Google Sheets)
- **Type**: Google Sheets Integration
- **Operation**: Append or Update
- **Purpose**: Stores job and company data in spreadsheet
- **Columns Saved**:
  - Email
  - Company Name
  - Company Website
  - Job Apply URL
  - Sector
  - Experience Level
  - Job Description
- **Matching Column**: Company Name (prevents duplicates)

### 10. **If**
- **Type**: Conditional Node
- **Purpose**: Additional logic/filtering (currently not configured)

---

## Prerequisites

### Required Credentials
1. **Apify API**
   - Sign up at [apify.com](https://apify.com)
   - Get API token from account settings
   - Add credentials in n8n as "Apify(Nahin)"

2. **Google Sheets OAuth2**
   - Create Google Cloud Project
   - Enable Google Sheets API
   - Create OAuth2 credentials
   - Add credentials in n8n as "sheet(Nahin)"

### Required Setup
- Google Sheets document with ID: `1V-SJaw827qvPOR6TGitE_WDLk6tyn0mNeXh1jAm9DTA`
- Sheet must have columns: email, company name, company website, sector, experience, job apply url, job description

---

## Installation

1. **Import Workflow**
   ```
   - Open n8n
   - Click "Import from File"
   - Select the Lead Generation.json file
   ```

2. **Configure Credentials**
   - Set up Apify API credentials
   - Set up Google Sheets OAuth2 credentials

3. **Update Google Sheet ID** (if needed)
   - Open "Append or update row in sheet" node
   - Update documentId to your Google Sheet ID

4. **Activate Workflow**
   - Click "Active" toggle to enable the workflow

---

## Usage

1. **Access the Form**
   - Navigate to the webhook URL provided by the form trigger
   - Fill in:
     - **Role**: e.g., "Software Engineer", "Data Analyst"
     - **Location**: e.g., "New York", "Remote"

2. **Submit Form**
   - The workflow will automatically execute
   - Processing time: ~2-5 minutes depending on results

3. **View Results**
   - Open your Google Sheet
   - Data will be populated with job listings and company information

---

## Data Flow

```
User Form Input
    ↓
LinkedIn Job Search (10 results)
    ↓
Process Each Job (Loop)
    ↓
Scrape Company Info from LinkedIn
    ↓
Fetch Company Website HTML
    ↓
Extract Emails via Regex
    ↓
Save to Google Sheets
```

---

## Output Data Structure

Each row in Google Sheets contains:
- **email**: Contact email(s) found on company website
- **company name**: Name of the hiring company
- **company website**: Company website URL
- **job apply url**: LinkedIn job application URL
- **sector**: Industry/sector of the company
- **experience**: Required experience level
- **job description**: Full job description from LinkedIn

---

## Limitations

- **LinkedIn Scraping**: Limited to 10 job results per search
- **Email Extraction**: Only finds emails visible in HTML (may miss emails behind forms/JavaScript)
- **Rate Limits**: Apify has rate limits based on your plan
- **Duplicate Handling**: Updates existing rows based on company name

---

## Troubleshooting

### Workflow Not Starting
- Check if workflow is activated (toggle should be ON)
- Verify webhook URL is accessible

### No Jobs Found
- Check LinkedIn has jobs matching your criteria
- Try broader search terms
- Verify Apify credits are available

### No Emails Found
- Some websites don't display emails publicly
- Emails may be behind contact forms
- Check if HTTP request successfully fetched website

### Google Sheets Not Updating
- Verify Google Sheets credentials are valid
- Check sheet ID and sheet name are correct
- Ensure sheet has correct column headers

---

## Customization

### Change Number of Results
Edit "Run an Actor and get dataset" node:
```json
"rows": 10  // Change to desired number
```

### Change Batch Size
Edit "Loop Over Items" node:
```json
"batchSize": 10  // Change batch size
```

### Add More Fields
Edit "Append or update row in sheet" node and add columns in the mapping section

### Filter Results
Configure the "If" node with conditions to filter specific results

---

## Best Practices

1. **Test with Small Batches**: Start with 5-10 results before scaling up
2. **Monitor Credits**: Keep track of Apify credits usage
3. **Regular Maintenance**: Clean up duplicate entries in Google Sheets
4. **Respectful Scraping**: Adhere to LinkedIn's terms of service
5. **Data Privacy**: Handle email data responsibly and comply with GDPR/privacy laws

---

## Support

For issues with:
- **n8n**: Check [n8n documentation](https://docs.n8n.io)
- **Apify**: Visit [Apify docs](https://docs.apify.com)
- **Google Sheets API**: See [Google Sheets API docs](https://developers.google.com/sheets/api)

---

## License

This workflow is provided as-is for educational and business purposes.

---

## Version
- **Workflow Version**: 1.0
- **n8n Version**: Compatible with n8n v1.0+
- **Last Updated**: 2025

---

