    import { chromium, Browser, Page } from 'playwright';

    class HomePage {
      constructor(private page: Page) {}

      async goToHomePage() {
        await this.page.goto('https://example.com');
      }

      async searchProduct(productName: string) {
        await this.page.fill('#search-input', productName);
        await this.page.click('#search-button');
      }

      async clickProductListing() {
        await this.page.click('.product-listing');
      }
    }

    class CartPage {
      constructor(private page: Page) {}

      async verifyCartItem() {
        await this.page.goto('https://example.com/cart');
        const cartItem = await this.page.$('.cart-item');
        if (cartItem) {
          const itemName = await cartItem.textContent('.item-name');
          const itemPrice = await cartItem.textContent('.item-price');
          console.log(`Item added to cart: ${itemName} (${itemPrice})`);
        }
      }
    }

    class CheckoutPage {
      constructor(private page: Page) {}

      async fillShippingForm(name: string, address: string) {
        await this.page.fill('#shipping-form input[name="name"]', name);
        await this.page.fill('#shipping-form input[name="address"]', address);
      }

      async fillPaymentForm(cardNumber: string) {
        await this.page.fill('#payment-form input[name="cardNumber"]', cardNumber);
      }

      async submitOrder() {
        await this.page.click('#submit-order-button');
      }

      async waitForConfirmationPage() {
        await this.page.waitForSelector('.confirmation-page');
      }

      async getOrderDetails() {
        const orderDetails = await this.page.textContent('.order-details');
        console.log('Order Confirmation:', orderDetails);
      }
    }

    async function runE2ETest(): Promise<void> {
      let browser: Browser | undefined;
      let page: Page | undefined;

      try {
        browser = await chromium.launch();
        page = await browser.newPage();

        const homePage = new HomePage(page);
        const cartPage = new CartPage(page);
        const checkoutPage = new CheckoutPage(page);

        await homePage.goToHomePage();
        await homePage.searchProduct('Product Name');
        await homePage.clickProductListing();

        await cartPage.verifyCartItem();

        await checkoutPage.fillShippingForm('John Doe', '123 Street');
        await checkoutPage.fillPaymentForm('1234567890');
        await checkoutPage.submitOrder();

        await checkoutPage.waitForConfirmationPage();
        await checkoutPage.getOrderDetails();

        await browser.close();
      } catch (error) {
        console.error('An error occurred:', error);
        if (browser) await browser.close();
      }
    }

    runE2ETest();
