# n8n-nodes-lusha

Complete **Lusha API integration** for n8n with contact enrichment, company enrichment, and prospecting capabilities. This community node provides full access to Lusha's powerful data enrichment platform directly within your n8n workflows.

## ✨ Features

- 🔍 **Contact Enrichment**: Single and bulk contact data enrichment
- 🏢 **Company Enrichment**: Single and bulk company data enrichment  
- 📊 **Prospecting**: Advanced contact and company search with filters
- ⚡ **High Performance**: Optimized for large-scale data operations
- 🛡️ **Error Handling**: Robust validation and error management

## 🚀 Installation

### Prerequisites
- n8n version 0.187.0 or higher
- Valid Lusha API key ([Get yours here](https://dashboard.lusha.com/enrich/api))

### Install via n8n Community Nodes
1. Go to **Settings** → **Community Nodes** in your n8n instance
2. Search for `n8n-nodes-lusha`
3. Click **Install**

### Install via npm
```bash
npm install n8n-nodes-lusha
```

### Install via Docker
Add to your n8n Dockerfile:
```dockerfile
RUN npm install -g n8n-nodes-lusha
```

## ⚙️ Configuration

1. **Get API Key**: Obtain your Lusha API key from [Lusha Dashboard](https://dashboard.lusha.com/enrich/api)
2. **Add Credentials**: 
   - Go to **Credentials** in n8n
   - Create new **Lusha API** credential
   - Enter your API key
3. **Start Building**: Add the Lusha node to your workflows!

## 📋 Available Actions

### 📧 Contact Actions

#### Enrich Single Contact
Enrich individual contacts with email addresses, phone numbers, and professional details.

**Required Fields** (at least one):
- Email address
- LinkedIn URL  
- First Name + Last Name + Company Name/Domain

**Output**: Complete contact profile with emails, phones, job details, and company information.

#### Enrich Multiple Contacts
Process up to 100 contacts in a single request for bulk operations.

**Input**: JSON array of contacts with identification fields
**Features**:
- Bulk processing for efficiency
- Email/phone filtering options
- Credit optimization

### 🏢 Company Actions

#### Enrich Company
Get comprehensive company data including location, size, industry, and contact information.

**Required Fields** (at least one):
- Company name
- Company domain
- Company ID

**Output**: Detailed company profile with location, size, revenue, industry classification, and technologies.

#### Enrich Multiple Companies
Bulk company enrichment for processing multiple companies simultaneously.

**Input**: JSON array of companies with identification fields
**Features**: Optimized for large datasets and CRM integrations

### 🔍 Prospecting Actions

#### Search Contacts
Advanced contact search with sophisticated filtering options.

**Filters Available**:
- Geographic targeting (50+ countries)
- Department filtering (Sales, Marketing, Engineering, etc.)
- Seniority levels (C-Suite, Director, Manager, etc.)
- Company criteria
- Data availability filters

**Output**: Paginated results with contact previews and search metadata

#### Enrich Contacts from Search
Convert search results into full contact profiles with complete data.

**Process**: Search → Select → Enrich workflow for targeted prospecting

#### Search Companies
Comprehensive company search with industry and location filters.

**Filters Available**:
- Industry classification
- Geographic targeting
- Company size ranges
- Revenue ranges
- Technology stack

#### Enrich Companies from Search
Transform company search results into detailed company profiles.

## 🛠️ Usage Examples

### Basic Contact Enrichment
```json
{
  "firstName": "John",
  "lastName": "Doe", 
  "companyName": "Acme Corp"
}
```

### Bulk Contact Processing
```json
[
  {
    "contactId": "1",
    "email": "john@acme.com"
  },
  {
    "contactId": "2", 
    "firstName": "Jane",
    "lastName": "Smith",
    "companyDomain": "example.com"
  }
]
```

### Contact Prospecting Workflow
1. **Search Contacts** with department="Sales" and country="United States"
2. **Review Results** and select target contacts
3. **Enrich Contacts** to get full profiles with contact details

## 🔧 Advanced Configuration

### Error Handling
The node includes comprehensive error handling:
- Input validation with clear error messages
- API rate limit management
- Credential validation
- Network error recovery

### Performance Optimization
- Automatic batching for bulk operations
- Efficient pagination handling
- Memory-optimized data processing
- Concurrent request management

### Data Privacy
- GDPR compliance features
- Data retention controls
- Consent management integration
- EU contact identification

## 📊 Output Data Structure

### Contact Data Includes:
- **Personal**: Name, location, contact tags
- **Professional**: Job title, seniority, departments
- **Contact Info**: Email addresses, phone numbers, LinkedIn profile
- **Company**: Full company details and location
- **Verification**: Confidence scores and data freshness

### Company Data Includes:
- **Basic Info**: Name, description, domain, logo
- **Location**: Full address, coordinates, multiple locations
- **Business**: Industry, size, revenue, founded date
- **Technology**: Tech stack, tools, platforms
- **Funding**: Investment rounds, valuation, investors
- **Intent**: Buying signals and growth indicators

### Development Setup
```bash
git clone https://github.com/carolpot/n8n-nodes-lusha.git
cd n8n-nodes-lusha
npm install
npm run build
```

### Testing
```bash
npm test
npm run lint
```

## 📝 Changelog

### v1.0.0
- Initial release with complete Lusha API coverage

## 🆘 Support

- **Documentation**: [Lusha API Docs](https://docs.lusha.com/)
- **Community**: [n8n Community Forum](https://community.n8n.io/)
- **Lusha Support**: [Lusha Help Center](https://help.lusha.com/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⭐ Credits

Built with ❤️ for the n8n community. This is an unofficial integration created by the community.

**Lusha** is a trademark of Lusha Ltd. This integration is not officially affiliated with or endorsed by Lusha Ltd.

---

**⭐ If this integration helps your workflows, please give it a star on GitHub!**
