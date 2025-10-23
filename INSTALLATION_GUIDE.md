# MonedaPay Payment Gateway - Installation Guide

## System Requirements

### Magento Requirements
- **Magento Version**: 2.4.0 or higher
- **PHP Version**: 8.1 or higher
- **Required Extensions**: cURL, JSON, OpenSSL
- **MySQL Version**: 8.0 or higher
- **Memory Limit**: 2GB minimum

### Server Requirements  
- **Web Server**: Apache 2.4 or Nginx 1.18+
- **SSL Certificate**: Required for production
- **Outbound HTTPS**: Must allow connections to MonedaPay APIs

## Pre-Installation

### 1. Backup Your Store
```bash
# Create full backup
tar -czf magento_backup_$(date +%Y%m%d).tar.gz /path/to/magento/
```

### 2. MonedaPay Account Setup
1. Sign up for MonedaPay merchant account
2. Complete KYC verification
3. Obtain API credentials:
   - Merchant ID
   - Shop ID  
   - Private Key

## Installation Methods

### Method 1: Adobe Commerce Marketplace (Recommended)

1. **Purchase from Marketplace**
   - Go to Adobe Commerce Marketplace
   - Search for "MonedaPay Payment Gateway"
   - Purchase and add to cart
   
2. **Install via Component Manager**
   - Access Admin Panel → System → Web Setup Wizard
   - Go to Component Manager → Install
   - Find MonedaPay extension and install
   
3. **Enable Module**
   ```bash
   php bin/magento module:enable MonedaPay_MonedaPay
   php bin/magento setup:upgrade
   php bin/magento cache:clean
   ```

### Method 2: Composer Installation

```bash
# Add package
composer require moneda/moneda-ecommerce-magento

# Enable module
php bin/magento module:enable MonedaPay_MonedaPay

# Run upgrade
php bin/magento setup:upgrade

# Deploy static content
php bin/magento setup:static-content:deploy

# Clear caches
php bin/magento cache:clean
php bin/magento cache:flush
```

### Method 3: Manual Installation

1. **Download Package**
   - Download from Adobe Commerce Marketplace
   - Extract ZIP file
   
2. **Upload Files**
   ```bash
   # Create directory
   mkdir -p app/code/MonedaPay/MonedaPay
   
   # Copy files
   cp -r extracted_files/* app/code/MonedaPay/MonedaPay/
   
   # Set permissions
   chmod -R 755 app/code/MonedaPay/
   ```

3. **Enable Module**
   ```bash
   php bin/magento module:enable MonedaPay_MonedaPay
   php bin/magento setup:upgrade
   php bin/magento cache:clean
   ```

## Configuration

### 1. Access Configuration
- Admin Panel → Stores → Configuration
- Sales → Payment Methods
- Find "Moneda Pay" section

### 2. Basic Settings
- **Active**: Yes
- **Title**: MonedaPay (or custom title)
- **Merchant ID**: Your MonedaPay merchant ID
- **Shop ID**: Your MonedaPay shop ID
- **Private Key**: Your MonedaPay private key
- **Environment**: 
  - Sandbox (for testing)
  - Production (for live transactions)

### 3. Advanced Settings
- **New Order Status**: pending_payment
- **Payment from Applicable Countries**: All Allowed Countries
- **Sort Order**: 100 (or preferred position)
- **Debug Mode**: Yes (testing only)

### 4. Country Restrictions (Optional)
- Set "Payment from Applicable Countries" to "Specific Countries"
- Select allowed countries from "Payment from Specific Countries"

## Post-Installation

### 1. Test Configuration
```bash
# Check module status
php bin/magento module:status MonedaPay_MonedaPay

# Verify configuration
php bin/magento config:show payment/moneda_pay/active
```

### 2. Test Payment Flow
1. Create test order in sandbox environment
2. Verify payment redirection works
3. Test webhook callbacks
4. Confirm order status updates

### 3. Production Checklist
- [ ] Switch to Production environment
- [ ] Update API credentials
- [ ] Disable Debug Mode
- [ ] Test live transaction
- [ ] Configure webhook URLs in MonedaPay dashboard

## Troubleshooting

### Common Issues

**Module Not Visible**
```bash
# Clear cache and recompile
php bin/magento cache:clean
php bin/magento setup:di:compile
```

**Payment Method Not Available**
- Check module is enabled: `php bin/magento module:status`
- Verify configuration is complete
- Check country restrictions
- Ensure store currency is supported

**API Connection Issues**
- Verify API credentials
- Check firewall/server restrictions
- Test connectivity: `curl -I https://api.monedapay.com`

**Order Status Not Updating**
- Verify webhook URLs in MonedaPay dashboard
- Check server can receive external HTTP requests
- Review logs in `var/log/monedapay/`

### Log Files
- **Info Log**: `var/log/monedapay/info.log`
- **Error Log**: `var/log/monedapay/critical.log`
- **System Log**: `var/log/system.log`

### Support Commands
```bash
# Module information
php bin/magento module:status MonedaPay_MonedaPay

# Configuration check
php bin/magento config:show payment/moneda_pay

# Clear specific cache
php bin/magento cache:clean config

# Reindex if needed
php bin/magento indexer:reindex
```

## Uninstallation

### Remove Module
```bash
# Disable module
php bin/magento module:disable MonedaPay_MonedaPay

# Remove via composer (if installed via composer)
composer remove moneda/moneda-ecommerce-magento

# Or remove manually
rm -rf app/code/MonedaPay/MonedaPay

# Run upgrade
php bin/magento setup:upgrade
php bin/magento cache:clean
```

## Support

For installation assistance:
- **Email**: info@qoliber.com
- **Documentation**: https://docs.monedapay.com/magento2
- **Requirements**: Include Magento version, PHP version, and error logs