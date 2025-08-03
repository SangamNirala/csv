# 🎵 n8n Audio & Image to PDF Workflow

## Overview
This n8n workflow automates the process of:
1. Collecting audio files from Google Drive and images via form upload
2. Transcribing audio using AssemblyAI
3. Converting images to base64 format
4. Generating professional PDF reports combining transcription and images
5. Uploading the final PDF to Google Drive

## 📋 Requirements

### API Keys & Credentials Required
1. **AssemblyAI API Key**: `37ee3896d210470ab1465fe68db6e828` (already included)
2. **Google Drive API Credentials** (OAuth2 or Service Account)
3. **PDF Generation Service** (PDFShift.io or alternative)

### n8n Version
- Minimum n8n version: 1.0.0+
- Recommended: Latest stable version

## 🚀 Setup Instructions

### Step 1: Import Workflow
1. Copy the contents of `n8n_workflow_improved.json`
2. In n8n interface, go to **Workflows** → **Import from JSON**
3. Paste the JSON content and import

### Step 2: Configure Credentials

#### Google Drive Setup
1. Go to n8n **Settings** → **Credentials** → **Add Credential**
2. Select **Google Drive OAuth2 API**
3. Enter your Google OAuth2 credentials:
   - Client ID
   - Client Secret
   - Redirect URL: `{n8n_base_url}/rest/oauth2-credential/callback`
4. Authorize access to Google Drive

#### PDF Generation Service (PDFShift.io)
1. Sign up at [PDFShift.io](https://pdfshift.io)
2. Get your API key from dashboard
3. In n8n **Settings** → **Credentials** → **Add Credential**
4. Select **HTTP Basic Auth**
5. Username: `api`
6. Password: Your PDFShift API key

### Step 3: Configure Workflow Nodes

#### 1. Form Trigger Node
- **Node ID**: `form_trigger`
- **Configuration**: Already configured with form fields
- **URL**: Will be generated automatically when workflow is saved

#### 2. Google Drive Folder Configuration
- **Node**: "Upload PDF to Google Drive"
- **Folder ID**: Replace `1aBcDeFgHiJkLmNoPqRsTuVwXyZ123456789` with your actual Google Drive folder ID
- **How to get Folder ID**: 
  1. Go to your Google Drive folder
  2. Copy the URL: `https://drive.google.com/drive/folders/FOLDER_ID_HERE`
  3. Extract the FOLDER_ID_HERE part

#### 3. AssemblyAI Configuration
- **API Key**: Already configured (`37ee3896d210470ab1465fe68db6e828`)
- **Settings**: Uses best speech model with language detection

## 📊 Workflow Flow

### Main Process
1. **Form Submission** → User submits Google Drive audio URL and uploads image
2. **Google Drive Processing** → Downloads audio file from provided URL
3. **AssemblyAI Upload** → Uploads audio to AssemblyAI for processing
4. **Transcription Request** → Requests transcription with optimal settings
5. **Status Monitoring** → Polls transcription status until completion
6. **Data Processing** → Combines transcription with image data
7. **PDF Generation** → Creates professional PDF report
8. **Drive Upload** → Uploads final PDF to specified Google Drive folder

### Error Handling
- **Google Drive URL Validation**: Checks for valid shareable links
- **Transcription Status Monitoring**: Handles processing delays
- **Retry Logic**: Automatically retries failed operations
- **Error Reporting**: Clear error messages for troubleshooting

## 🎨 PDF Output Features

### Professional Design
- Modern, clean layout with gradient headers
- Responsive design that works well on all devices
- Professional typography and spacing

### Content Sections
1. **Header**: Report title and generation timestamp
2. **Processing Details**: User info, confidence scores, language detection
3. **Transcription**: Formatted transcription text with confidence indicator
4. **Image Display**: Uploaded image with proper scaling and styling
5. **Footer**: Branding and processing information

### Metadata Included
- Submitter name (if provided)
- Transcription confidence score
- Detected language
- Audio duration
- Processing timestamp

## 🔧 Customization Options

### Form Fields
You can modify the form by editing the "Form Trigger" node:
- Add/remove form fields
- Change field types (text, number, dropdown, etc.)
- Modify validation rules
- Update form styling

### PDF Styling
Customize the PDF appearance by editing the "Create PDF HTML Template" node:
- Change colors, fonts, layout
- Add company logos or branding
- Modify sections or add new ones
- Update CSS styling

### Processing Options
Configure AssemblyAI options in "Request Transcription" node:
- Speech model selection (`nano`, `best`)
- Language detection settings
- Punctuation and formatting options
- Audio analysis features (speaker detection, sentiment analysis)

## 📚 Usage Instructions

### For End Users
1. Navigate to the workflow's form URL (provided after deployment)
2. Enter a Google Drive shareable link to your audio file
3. Upload an image file (JPEG, PNG, GIF, WebP supported)
4. Optionally enter your name for the report
5. Submit the form
6. Wait for processing (typically 1-5 minutes depending on audio length)
7. Find the generated PDF in your specified Google Drive folder

### Google Drive Audio Link Format
Supported formats:
- `https://drive.google.com/file/d/FILE_ID/view`
- `https://drive.google.com/open?id=FILE_ID`
- `https://drive.google.com/uc?id=FILE_ID`

### Supported Audio Formats
AssemblyAI supports:
- MP3, MP4, M4A, AAC
- WAV, FLAC, AIFF
- WebM, OGG
- Maximum file size: 5GB

### Supported Image Formats
- JPEG, JPG, PNG, GIF, WebP
- Maximum file size: 5MB (configurable)

## 🛠️ Troubleshooting

### Common Issues

#### "Could not extract file ID from Google Drive URL"
- Ensure the Google Drive link is shareable
- Check the link format matches supported patterns
- Verify the file has public access permissions

#### "Transcription failed"
- Check if audio file is accessible and not corrupted
- Verify AssemblyAI API key is valid
- Ensure audio file is in supported format

#### "PDF generation failed"
- Verify PDFShift.io credentials are correct
- Check if the service has sufficient quota
- Review HTML template for syntax errors

#### "Google Drive upload failed"
- Confirm Google Drive credentials are properly configured
- Check if the target folder exists and is accessible
- Verify folder permissions allow file uploads

### Debug Mode
Enable debug mode in n8n to see detailed execution logs:
1. Go to workflow settings
2. Enable "Save manual executions"
3. Check execution logs for detailed error information

## 🔒 Security Considerations

### API Key Management
- Store API keys securely in n8n credentials
- Rotate keys regularly
- Monitor API usage and quotas

### File Access
- Ensure Google Drive files have appropriate permissions
- Use service accounts for production environments
- Limit workflow access to authorized users only

### Data Privacy
- Consider data retention policies
- Implement proper access controls
- Review third-party service privacy policies

## 📈 Performance Optimization

### Workflow Efficiency
- Transcription time varies with audio length (typically 15-30% of audio duration)
- Large images may slow PDF generation
- Consider implementing queuing for high-volume usage

### Cost Considerations
- AssemblyAI charges per audio minute transcribed
- PDFShift.io has monthly conversion limits
- Google Drive API has quota limitations

## 🚀 Production Deployment

### Environment Setup
1. Use dedicated n8n instance for production
2. Configure proper SSL certificates
3. Set up monitoring and alerting
4. Implement backup strategies

### Scaling Considerations
- Use n8n clustering for high availability
- Consider implementing rate limiting
- Monitor resource usage and quotas

## 📞 Support

### Resources
- [n8n Documentation](https://docs.n8n.io/)
- [AssemblyAI Documentation](https://www.assemblyai.com/docs/)
- [Google Drive API Documentation](https://developers.google.com/drive/api)

### Workflow Updates
This workflow is version 2.0.0 and includes:
- Enhanced error handling
- Professional PDF styling
- Improved form validation
- Better status monitoring

For updates and improvements, check the workflow tags and version information.