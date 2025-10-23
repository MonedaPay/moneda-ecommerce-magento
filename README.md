# Ari10 Payment Gateway for Magento 2

Secure cryptocurrency payment processing for Magento 2 with real-time status updates.

## Features

- 🔒 **Secure Payment Processing** - Encrypted API communication and secure credential storage
- ⚡ **Real-time Updates** - Automatic order status synchronization via webhooks
- 🌍 **Multi-environment** - Support for both sandbox and production environments
- 📊 **Comprehensive Logging** - Debug mode with detailed transaction logs
- 🔧 **Easy Configuration** - Simple admin interface for setup

## Requirements

- Magento 2.4.0+
- PHP 8.1+
- Ari10 merchant account

## Installation

### Via Composer (Recommended)

```bash
# Install the package (uses composer package name)
composer require ari10/ari10-ecommerce-magento

# Enable the module (uses internal module name)
php bin/magento module:enable MonedaPay_MonedaPay

# Complete installation
php bin/magento setup:upgrade
php bin/magento cache:clean
```

### Manual Installation

1. Download and extract files to `app/code/MonedaPay/MonedaPay/`
2. Run the module commands above:
   ```bash
   php bin/magento module:enable MonedaPay_MonedaPay
   php bin/magento setup:upgrade
   php bin/magento cache:clean
   ```

### Important Note
- **Package Name**: `ari10/ari10-ecommerce-magento` (for composer installation)
- **Module Name**: `MonedaPay_MonedaPay` (for enable/disable commands)

## Configuration

1. Go to **Stores** → **Configuration** → **Sales** → **Payment Methods**
2. Find **Moneda Pay** and configure:
   - **Enabled**: Yes
   - **Environment**: Sandbox/Production
   - **Private Key**: Your Ari10 API key
   - **Debug Mode**: Enable for testing (disable in production)

## Support

For technical support and questions:
- **Email**: marketplace@ari10.com
- **Developer**: Ari10

## License

Open Software License v. 3.0 (OSL-3.0) - See [LICENSE.md](LICENSE.md)