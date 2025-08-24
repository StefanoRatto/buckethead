# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Buckethead Tool - An advanced security tool for detecting AWS S3 bucket takeover vulnerabilities in web applications. The tool reads target domains from tenants.txt, performs CSP analysis on their login pages, and conducts comprehensive S3 bucket security assessments with enhanced detection capabilities and intelligent deduplication.

## Development Setup

### Virtual Environment
Always work within the virtual environment:
```bash
source .venv/bin/activate  # Linux/Mac
# or
.venv\Scripts\activate     # Windows
```

### Dependencies Installation
```bash
pip install -r requirements.txt
```

### System Requirements
- **tenants.txt**: File containing target domains (one per line)
  - Example content: example.com, test-site.org, etc.
  - Targets will be used directly as domains for scanning

## Running the Tool

### Basic Commands
- `./bh` - Run scan against targets from tenants.txt and auto-export results to CSV

## Architecture

### Main Components
- **BucketheadTool**: Main orchestration class
- **Logger**: UTC-based logging to console and bh.log file
- **Database**: SQLite-based storage with tables for executions, subdomains, CSPs, and S3 buckets
- **S3 Vulnerability Detection**: Multi-method approach using AWS APIs, HTTP checks, DNS resolution, and permissions validation

### Optimized Core Workflow (3-Phase Architecture)
1. **Dependency validation** (tenants.txt file availability)
2. **Target loading** from tenants.txt file with standardized progress tracking
3. **PHASE 1: CONCURRENT CSP COLLECTION** 
   - Parallel HTTP requests to all https://TARGET/login endpoints
   - ThreadPoolExecutor with optimized concurrency (50 workers max)
   - ~75% faster than sequential processing
   - Cloudflare 403 detection with detailed blocking statistics and recommendations
   - Standardized progress bars with consistent 80-character width formatting
4. **PHASE 2: UNIQUE S3 BUCKET EXTRACTION AND NORMALIZATION**
   - Extract all S3 bucket FQDNs from collected CSPs using comprehensive regex patterns
   - Advanced bucket FQDN normalization to eliminate duplicates:
     * Fixes double dots (s3..amazonaws.com -> s3.amazonaws.com)
     * Standardizes case (BUCKET.S3.AMAZONAWS.COM -> bucket.s3.amazonaws.com)
     * Removes trailing dots and extra whitespace
     * Handles multiple URL formats (virtual-hosted, path-style, regional)
   - Create unique bucket set with target mapping
   - Report duplicate elimination statistics
5. **PHASE 3: ENHANCED SINGLE-PASS VULNERABILITY ASSESSMENT**
   - Enhanced bucket name parsing supporting all S3 URL formats
   - Region-aware S3 client initialization and multi-region checking
   - Consolidated detection strategy with rate limiting and retry logic
   - Exponential backoff for AWS API calls (up to 3 retries)
   - Check each unique S3 bucket only once using enhanced detection system
   - Map vulnerability results back to all affected targets
   - Real-time vulnerability alerts with target reference counts
6. **Database storage** with unique run_id tracking and comprehensive target mapping
7. **Tenant-centric CSV export** with aggregated S3 bucket and vulnerability data
8. **Enhanced scan summary** with detailed statistics, unique bucket status, and insights

### Database Schema
- `executions`: run_id, timestamp, domain
- `subdomains`: run_id, subdomain
- `csps`: run_id, subdomain, csp_content  
- `s3_buckets`: run_id, subdomain, bucket_fqdn, is_vulnerable, vulnerability_details

### Key Features
- **HIGHLY OPTIMIZED 3-PHASE ARCHITECTURE** for maximum performance
- **Concurrent CSP collection** with ThreadPoolExecutor (50+ requests/sec)
- **Smart duplicate elimination** - unique S3 buckets checked only once with advanced normalization
- **Enhanced S3 bucket detection** with region-aware checking and comprehensive URL parsing
- **Cloudflare protection detection** with blocking statistics and user recommendations
- **Standardized progress bars** with consistent 80-character formatting across all phases
- **Advanced bucket FQDN normalization** eliminates duplicates from regex variations
- **Rate limiting and retry logic** with exponential backoff for reliable AWS API calls
- **Comprehensive scan summary** with individual bucket vulnerability status
- ASCII art banner with version display  
- Target-based scanning from tenants.txt file
- Comprehensive logging with UTC timestamps
- SQLite database persistence with target mapping
- **Tenant-centric CSV export** with aggregated S3 and vulnerability data
- Color-coded console output with phase indicators
- Real-time vulnerability alerts during assessment with target context
- Graceful interrupt handling (Ctrl+C twice) with partial result preservation

### CSV Export Format
**One entry per target** with comprehensive aggregated data:
- `Run ID, Timestamp, Domain, Target`
- `Has CSP, CSP Content (truncated if >500 chars)`
- `S3 Buckets Count, S3 Buckets List (semicolon-separated)`
- `Vulnerable Buckets Count, Vulnerable Buckets List`
- `Vulnerability Details (detailed per bucket)`

## Enhanced S3 Bucket Takeover Detection Implementation

The tool implements an enhanced consolidated detection system with the following improvements:

### Enhanced Bucket Name Parsing (`_parse_bucket_name_from_fqdn`)
- **Virtual-hosted style**: bucket-name.s3.amazonaws.com
- **Regional virtual-hosted**: bucket-name.s3-region.amazonaws.com  
- **Path-style**: s3.amazonaws.com/bucket-name
- **Regional path-style**: s3-region.amazonaws.com/bucket-name
- **CloudFront/CDN detection**: Gracefully handles d123456.cloudfront.net URLs
- **Region extraction**: Automatically detects AWS region from URL structure
- **Validation**: AWS S3 naming rule compliance checking

### Region-Aware Detection Strategy (`_enhanced_bucket_vulnerability_check`)
- **Primary Method**: Enhanced AWS API with region awareness and retry logic
- **Secondary Method**: HTTP-based verification with retry logic
- **Tertiary Method**: DNS resolution (fallback only for inconclusive cases)
- **Multi-region checking**: Tests detected region first, then common regions (us-east-1, us-west-2, eu-west-1)
- **Rate limiting protection**: Exponential backoff (2^attempt seconds, up to 3 retries)
- **Definitive results**: Returns None for inconclusive results, triggering fallback methods

### Enhanced AWS API Method (`_check_bucket_with_enhanced_aws_api`)
- **Region-aware clients**: Creates S3 clients for specific regions using `_get_s3_client_for_region`
- **Comprehensive checking**: head_bucket, list_objects_v2, and permission analysis
- **Retry logic**: Handles transient errors with exponential backoff
- **Multi-region validation**: Checks multiple AWS regions before concluding bucket doesn't exist
- **Error classification**: Distinguishes between temporary errors (retry) vs permanent errors (conclude)

### HTTP Verification Method (`_check_bucket_via_http`)
- **Retry logic**: Up to 3 attempts with 1-second delays
- **Content analysis**: Checks for "NoSuchBucket" and "bucket does not exist" indicators
- **Status code interpretation**: 404 (potentially vulnerable), 403 (secured), 200 (public)
- **Graceful failure**: Returns None for inconclusive results

### DNS Resolution Fallback (`_check_dns_resolution_enhanced`)
- **Least reliable method**: Used only when other methods are inconclusive
- **Enhanced error handling**: Distinguishes network issues from DNS failures
- **Conservative approach**: Marks as "POTENTIALLY VULNERABLE" rather than definitive

### Bucket FQDN Normalization (`_normalize_s3_bucket_fqdn`)
- **Double dot elimination**: s3..amazonaws.com -> s3.amazonaws.com
- **Case standardization**: BUCKET.S3.AMAZONAWS.COM -> bucket.s3.amazonaws.com
- **Trailing dot removal**: bucket.s3.amazonaws.com. -> bucket.s3.amazonaws.com
- **Multiple dot handling**: s3...amazonaws.com -> s3.amazonaws.com
- **Whitespace trimming**: Removes leading/trailing spaces

### Detection Flow Improvements
- **Consolidated strategy**: Single entry point with intelligent method selection
- **Early validation**: Skip processing for invalid bucket names
- **Definitive results**: Each method returns definitive vulnerable/safe or None for inconclusive
- **Fallback chain**: Primary -> Secondary -> Tertiary method progression
- **Comprehensive error handling**: Graceful handling of network issues, API limits, and invalid responses

## Files to Keep in Mind
- `ar` - Main executable (renamed from ar.py)
- `tenants.txt` - Input file containing target domains (one per line) - CRITICAL DEPENDENCY
- `bh.db` - SQLite database with execution history (git-ignored)
- `bh.log` - Comprehensive log file with UTC timestamps (git-ignored)
- `exports/` - CSV export directory with timestamped results (git-ignored)
- `requirements.txt` - Python dependencies including python-dotenv, boto3, tqdm, requests
- `.env` - Optional AWS credentials configuration (git-ignored)
- `.venv/` - Virtual environment directory (git-ignored)
- `CLAUDE.md` - This documentation file with development guidance

## AWS Credentials Configuration (Optional but Recommended)
- Create `.env` file in project root for enhanced detection accuracy
- Required variables for 95%+ detection accuracy:
  ```
  USE_AWS_CREDENTIALS=true
  AWS_ACCESS_KEY_ID=your_access_key_here
  AWS_SECRET_ACCESS_KEY=your_secret_key_here
  AWS_DEFAULT_REGION=us-east-1
  ```
- Tool gracefully degrades to HTTP/DNS methods without credentials
- Region-aware clients automatically created for detected bucket regions

## Progress Tracking and User Experience
- **Standardized progress bars**: All phases use consistent 80-character width formatting
- **Real-time statistics**: CSP collection shows found count, S3 checking shows vulnerability count
- **Cloudflare detection**: Automatic detection and reporting of Cloudflare 403 blocks with recommendations
- **Graceful interruption**: Ctrl+C twice for immediate shutdown, once for graceful completion
- **Partial results**: Interrupted scans still export partial results to CSV
- **Color-coded alerts**: Red vulnerability alerts, green phase indicators, magenta statistics

## Security Focus
This is a defensive security tool designed to identify potential S3 bucket takeover vulnerabilities in web applications and infrastructure. All functionality is focused on detection and reporting, not exploitation.