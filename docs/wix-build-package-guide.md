# KLN Studios "Build Your Package" Implementation Guide

This document outlines how to recreate an interactive "Build Your Package" configurator for the KLN Studios website (built on Wix) similar to the workstation builder experience on Xidax. It includes a reusable JSON prompt that defines the available options, Velo (Wix JavaScript) code to drive the UI, and step-by-step configuration instructions.

## 1. JSON Prompt (Configurator Schema)

Use the JSON below as a canonical representation of the package configuration structure. It can be saved inside Wix as a `public/builderConfig.js` file or stored in a Wix Data collection. Each category contains the options a visitor can pick from, along with price deltas and descriptive copy.

```json
{
  "builderId": "kln-studios-builder-v1",
  "title": "KLN Studios — Build Your Package",
  "basePrice": 2199,
  "currency": "USD",
  "summary": "Configure a production-ready workstation package tailored for creative professionals.",
  "ctaLabel": "Request Your Custom Quote",
  "categories": [
    {
      "id": "workstationTier",
      "title": "Workstation Tier",
      "required": true,
      "selectionType": "single",
      "options": [
        {
          "id": "essential",
          "label": "Essential Creator",
          "priceDelta": 0,
          "description": "Best for audio editing, podcasting, and light motion graphics."
        },
        {
          "id": "professional",
          "label": "Professional Studio",
          "priceDelta": 850,
          "description": "Optimized for 4K video editing, 3D visualization, and multi-app workflows."
        },
        {
          "id": "enterprise",
          "label": "Enterprise Production",
          "priceDelta": 1800,
          "description": "Dual-CPU power for large renders, Unreal Engine, and collaborative studios."
        }
      ]
    },
    {
      "id": "cpu",
      "title": "Processor",
      "required": true,
      "selectionType": "single",
      "options": [
        {
          "id": "intel-i7",
          "label": "Intel® Core™ i7 14700K",
          "priceDelta": 0,
          "description": "20 cores | 28 threads | Up to 5.6 GHz"
        },
        {
          "id": "intel-i9",
          "label": "Intel® Core™ i9 14900K",
          "priceDelta": 420,
          "description": "24 cores | 32 threads | Up to 6.0 GHz"
        },
        {
          "id": "threadripper",
          "label": "AMD Ryzen™ Threadripper™ PRO 7965WX",
          "priceDelta": 1375,
          "description": "24 cores | 48 threads | Ideal for heavy renders and simulations"
        }
      ]
    },
    {
      "id": "gpu",
      "title": "Graphics",
      "required": true,
      "selectionType": "single",
      "options": [
        {
          "id": "rtx-4070ti",
          "label": "NVIDIA® GeForce RTX™ 4070 Ti SUPER",
          "priceDelta": 0,
          "description": "12 GB GDDR6X | Ray tracing acceleration for creative apps"
        },
        {
          "id": "rtx-4090",
          "label": "NVIDIA® GeForce RTX™ 4090",
          "priceDelta": 950,
          "description": "24 GB GDDR6X | Best for VR, real-time 3D, and AI workloads"
        },
        {
          "id": "rtx-6000",
          "label": "NVIDIA® RTX™ 6000 Ada Generation",
          "priceDelta": 2650,
          "description": "48 GB GDDR6 | ISV-certified for mission-critical production"
        }
      ]
    },
    {
      "id": "memory",
      "title": "Memory",
      "required": true,
      "selectionType": "single",
      "options": [
        {
          "id": "64gb",
          "label": "64 GB DDR5 5600 MHz",
          "priceDelta": 0,
          "description": "Balanced capacity for most creative suites"
        },
        {
          "id": "128gb",
          "label": "128 GB DDR5 5600 MHz",
          "priceDelta": 350,
          "description": "For multitasking across DAWs, Adobe, and 3D apps"
        },
        {
          "id": "256gb",
          "label": "256 GB DDR5 5200 MHz",
          "priceDelta": 880,
          "description": "For orchestral templates, simulation, and large scene editing"
        }
      ]
    },
    {
      "id": "storage",
      "title": "Primary Storage",
      "required": true,
      "selectionType": "single",
      "options": [
        {
          "id": "2tb-nvme",
          "label": "2 TB PCIe Gen4 NVMe SSD",
          "priceDelta": 0,
          "description": "Fast OS and project drive"
        },
        {
          "id": "4tb-nvme",
          "label": "4 TB PCIe Gen4 NVMe SSD",
          "priceDelta": 360,
          "description": "Expansive headroom for active projects"
        },
        {
          "id": "8tb-nvme",
          "label": "8 TB PCIe Gen4 NVMe SSD",
          "priceDelta": 980,
          "description": "Ultimate performance and space for massive media libraries"
        }
      ]
    },
    {
      "id": "addOns",
      "title": "Add-Ons",
      "required": false,
      "selectionType": "multi",
      "options": [
        {
          "id": "color-grading-monitor",
          "label": "27\" Color-Grading Monitor",
          "priceDelta": 640,
          "description": "Factory-calibrated 4K IPS panel with 99% DCI-P3 coverage"
        },
        {
          "id": "da-vinci-panel",
          "label": "DaVinci Resolve Speed Editor",
          "priceDelta": 295,
          "description": "Streamline color and edit workflows"
        },
        {
          "id": "onsite-installation",
          "label": "On-Site Installation & Calibration",
          "priceDelta": 850,
          "description": "White-glove delivery, studio setup, and performance tuning"
        }
      ]
    }
  ]
}
```

## 2. Velo Code Snippet

Add the following code to the page where you will host the configurator (e.g., `Page Code` in Wix Editor X or Wix Studio). The code expects UI elements with specific IDs (described in the configuration steps below) and uses the JSON schema to render options, update pricing, and push the final selection to a lead capture form.

```javascript
// File: Page Code (e.g., in the "Build Your Package" page)
import { builderConfig } from 'public/builderConfig.js';
import wixWindow from 'wix-window';
import wixLocation from 'wix-location';

let selectedOptions = {};
let runningTotal = builderConfig.basePrice;

$w.onReady(function () {
    initializeConfigurator();
    attachFormSubmission();
});

function initializeConfigurator() {
    $w('#builderTitle').text = builderConfig.title;
    $w('#builderSummary').text = builderConfig.summary;
    $w('#totalPrice').text = formatPrice(runningTotal);

    const repeater = $w('#categoryRepeater');
    repeater.data = builderConfig.categories;

    repeater.onItemReady(($item, itemData) => {
        $item('#categoryTitle').text = itemData.title;
        $item('#optionsRepeater').data = itemData.options.map(option => ({
            ...option,
            categoryId: itemData.id,
            selectionType: itemData.selectionType
        }));

        $item('#optionsRepeater').onItemReady(($optionItem, optionData) => {
            $optionItem('#optionLabel').text = optionData.label;
            $optionItem('#optionDescription').text = optionData.description;
            $optionItem('#optionPrice').text = optionData.priceDelta === 0
                ? 'Included'
                : `+${formatPrice(optionData.priceDelta)}`;

            $optionItem('#optionToggle').onChange((event) => {
                handleOptionSelection(optionData, event.target.checked);
                syncToggleState($item('#optionsRepeater'), optionData, event.target.checked);
            });
        });
    });
}

function handleOptionSelection(optionData, isSelected) {
    const { categoryId, selectionType, id, priceDelta } = optionData;

    if (!selectedOptions[categoryId]) {
        selectedOptions[categoryId] = new Set();
    }

    if (selectionType === 'single') {
        const previousSelections = Array.from(selectedOptions[categoryId]);
        previousSelections.forEach(previousId => {
            if (previousId !== id) {
                adjustTotal(-findPriceDelta(categoryId, previousId));
            }
        });
        selectedOptions[categoryId] = new Set();
    }

    if (isSelected) {
        selectedOptions[categoryId].add(id);
        adjustTotal(priceDelta);
    } else {
        selectedOptions[categoryId].delete(id);
        adjustTotal(-priceDelta);
    }

    $w('#totalPrice').text = formatPrice(runningTotal);
}

function syncToggleState(optionsRepeater, optionData, isSelected) {
    optionsRepeater.forEachItem(($optionItem, itemData) => {
        if (itemData.categoryId === optionData.categoryId && itemData.selectionType === 'single') {
            const shouldBeChecked = itemData.id === optionData.id ? isSelected : false;
            $optionItem('#optionToggle').checked = shouldBeChecked;
        }
    });
}

function adjustTotal(delta) {
    runningTotal = Math.max(builderConfig.basePrice, runningTotal + delta);
}

function findPriceDelta(categoryId, optionId) {
    const category = builderConfig.categories.find(cat => cat.id === categoryId);
    const option = category.options.find(opt => opt.id === optionId);
    return option ? option.priceDelta : 0;
}

function formatPrice(value) {
    return new Intl.NumberFormat('en-US', {
        style: 'currency',
        currency: builderConfig.currency
    }).format(value);
}

function attachFormSubmission() {
    $w('#submitButton').onClick(async () => {
        const missingRequired = builderConfig.categories
            .filter(cat => cat.required)
            .some(cat => !selectedOptions[cat.id] || selectedOptions[cat.id].size === 0);

        if (missingRequired) {
            wixWindow.openLightbox('MissingRequiredOptions');
            return;
        }

        const payload = buildSubmissionPayload();
        $w('#configPayload').value = JSON.stringify(payload, null, 2);
        await $w('#leadCaptureForm').submit();
        wixLocation.to(`/thank-you?builderId=${builderConfig.builderId}`);
    });
}

function buildSubmissionPayload() {
    const selections = builderConfig.categories.map(cat => ({
        categoryId: cat.id,
        label: cat.title,
        selections: cat.selectionType === 'multi'
            ? Array.from(selectedOptions[cat.id] || [])
            : Array.from(selectedOptions[cat.id] || [])[0]
    }));

    return {
        builderId: builderConfig.builderId,
        totalPrice: runningTotal,
        currency: builderConfig.currency,
        selections,
        timestamp: new Date().toISOString()
    };
}
```

### Sample `public/builderConfig.js`

Create a `Public` file in your Wix site (`Code Files › Public`) named `builderConfig.js` and paste the JSON prompt exported as JavaScript:

```javascript
// File: public/builderConfig.js
export const builderConfig = {
  /* Paste the JSON prompt from Section 1 here, converting keys to valid JS syntax */
};
```

## 3. Wix Configuration Steps

1. **Prepare the page layout**
   - In Wix Studio or Editor X, create a new page (e.g., "Build Your Package").
   - Add a hero section with text elements connected to `#builderTitle` and `#builderSummary`.
   - Insert a `Repeater` element and set its ID to `categoryRepeater`. Inside the repeater add:
     - A text element with the ID `categoryTitle`.
     - A nested repeater or box with ID `optionsRepeater` to display options.
     - Within the nested structure add text elements (`#optionLabel`, `#optionDescription`, `#optionPrice`) and a toggle/checkbox (`#optionToggle`).
   - Add a text element or rich text box to show the running total with ID `totalPrice`.

2. **Add a lead capture form**
   - Insert a Wix Form and set its ID to `leadCaptureForm`.
   - Add hidden text inputs for `configPayload` (multi-line text) so the JSON submission can be saved with the lead.
   - Include visible inputs (name, email, company, project timeline) as desired.
   - Add a button with ID `submitButton` tied to the form submission.

3. **Inject the configuration schema**
   - Open the `Code Files` panel, right-click the `Public` folder, and create `builderConfig.js`.
   - Export the JSON schema as a JavaScript object (`export const builderConfig = { ... }`).
   - If you prefer to manage options in Content Manager, create a collection (e.g., `BuilderCategories`) matching the schema. Fetch it using `wix-data.query` and map the dataset into the same shape expected by the code.

4. **Add and publish the Velo code**
   - Go to the page’s code panel and paste the Velo code from Section 2.
   - Confirm that the element IDs in the code match the components on the canvas.
   - Optional: add a lightbox named `MissingRequiredOptions` with messaging instructing visitors to finish required selections.

5. **Test the configurator**
   - Use Preview mode to ensure selections update the pricing and that required categories must be completed.
   - Submit the form to verify the payload JSON is saved in your Wix Contacts/CRM.
   - Iterate on styling to match the KLN Studios brand (e.g., replicate the layout and animations seen on the Xidax builder).

6. **Go live**
   - When satisfied, publish the site.
   - Monitor submissions under Wix CRM (each form entry will include the serialized `configPayload`).
   - Optionally connect the form to automation or email notifications to alert the sales team when a high-value configuration is submitted.

## 4. Enhancement Ideas

- **Dynamic Pricing API**: Move pricing deltas into a Wix Data collection so marketing can update pricing without code changes.
- **Saved Configurations**: Store submissions in a custom collection and email a permalink back to the visitor so they can revisit their build.
- **Analytics**: Push selection events to Google Analytics or Meta Pixel via `wixWindow.trackEvent` to understand popular configurations.
- **Merchandising**: Embed product photography or short videos within each option card to mimic the immersive storytelling on Xidax.

Following the above schema, code, and steps will allow you to launch a configurable "Build Your Package" experience on Wix that mirrors the interactivity and polish of the Xidax workstation builder while remaining flexible for KLN Studios' creative services.
