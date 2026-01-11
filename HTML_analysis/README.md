## Extracted Features For HTML Analysis

### 1. Content & Size Metrics
| Feature Name | Type | Utility |
|-------------|------|---------|
| html_length | Integer | Total size of the HTML document |
| text_length | Integer | Amount of visible text content |
| html_text_ratio | Float | Balance between text and HTML markup |
| num_special_chars | Integer | Obfuscation via excessive symbols |
| num_phishing_keywords | Integer | Overall phishing language intensity |
| phishing_keyword_ratio | Float | Normalized phishing keyword density |

---

### 2. HTML Structure & Complexity
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_tags | Integer | Overall HTML complexity |
| num_divs | Integer | Layout and nesting complexity |
| num_meta | Integer | Metadata presence |
| num_style_tags | Integer | Embedded CSS usage |
| num_inline_styles | Integer | Inline styling frequency |
| max_depth | Integer | DOM tree depth complexity |
| has_doctype | Boolean | Valid HTML document indicator |
| has_html_tag | Boolean | Presence of root HTML tag |
| has_head_tag | Boolean | Proper metadata section |
| has_body_tag | Boolean | Proper page structure |
| structure_legitimacy | Integer | Aggregate HTML validity score |

---

### 3. Forms & Input Analysis (Critical)
| Feature Name | Type | Utility |
|-------------|------|---------|
| has_form | Boolean | Indicates presence of forms |
| num_forms | Integer | Number of forms |
| num_inputs | Integer | Total input fields |
| num_buttons | Integer | User interaction elements |
| num_password_fields | Integer | Credential harvesting indicator |
| num_email_fields | Integer | Email collection detection |
| num_text_fields | Integer | Standard user input fields |
| num_hidden_fields | Integer | Hidden data exfiltration |
| num_submit_buttons | Integer | Form submission capability |
| inputs_per_form | Float | Credential capture complexity |
| has_login_form | Boolean | Authentication page detection |
| login_form_external_action | Boolean | **Critical phishing signal** |
| num_forms_external_action | Integer | Forms sending data externally |
| external_form_ratio | Float | External data exfiltration risk |
| form_has_empty_action | Boolean | Suspicious form configuration |
| form_has_php_action | Boolean | Server-side script handling |
| form_to_content_ratio | Float | Form density relative to content |
| input_to_text_ratio | Float | Input saturation vs content |
| form_density | Float | Forms vs total HTML elements |
| form_suspicion_score | Integer | Aggregated form risk score |
| password_form_uses_get | Boolean | Insecure password form submission via GET |
| password_form_uses_post | Boolean | Password form submission via POST (or default method) |
| num_password_forms_with_get | Integer | Number of password forms using GET |
| num_password_forms_with_post | Integer | Number of password forms using POST |
| has_captcha | Boolean | Presence of CAPTCHA / reCAPTCHA / hCAPTCHA |
| has_credit_card_fields | Boolean | Presence of possible credit card input fields |

---

### 4. Links & Navigation
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_links | Integer | Navigation density |
| num_external_links | Integer | External redirection count |
| external_link_ratio | Float | External navigation dominance |
| num_empty_links | Integer | Fake or misleading links |
| num_javascript_links | Integer | JavaScript-based navigation |
| link_density | Float | Links vs page structure |

---

### 5. Scripts & JavaScript Behavior
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_scripts | Integer | JavaScript usage |
| script_density | Float | Script dominance in the DOM |
| has_obfuscated_js | Boolean | Script obfuscation detection |
| num_external_scripts | Integer | Third-party script loading |
| external_script_ratio | Float | External JS dependency |
| has_popup_code | Boolean | Malicious interaction attempts |

---

### 6. Iframes & Embedded Content
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_iframes | Integer | Embedded content detection |
| iframe_density | Float | Iframe dominance |
| has_hidden_iframe | Boolean | Covert content embedding |
| num_external_iframes | Integer | External iframe loading |

---

### 7. Images & Media Resources
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_images | Integer | Visual content usage |
| num_external_images | Integer | External asset loading |
| external_image_ratio | Float | External media dependency |
| num_data_images | Integer | Base64 inline images |
| has_favicon | Boolean | Presence of favicon (legitimacy signal) |
| images_with_alt_ratio | Float | Alt-text ratio (quality / legitimacy indicator) |

---

### 8. Textual & Social Engineering Indicators
| Feature Name | Type | Utility |
|-------------|------|---------|
| urgency_keywords | Integer | Urgency manipulation |
| account_keywords | Integer | Account impersonation |
| credential_keywords | Integer | Login & password solicitation |
| financial_keywords | Integer | Financial fraud signals |
| action_keywords | Integer | Call-to-action pressure |
| threat_keywords | Integer | Fear-based coercion |
| login_with_urgency | Boolean | High-risk phishing pattern |
| credential_request_score | Integer | Credential theft severity |
| has_common_typos | Boolean | Common phishing typos indicator |
| mentions_popular_brand | Boolean | Brand impersonation indicator |

---

### 9. Title & Metadata Analysis
| Feature Name | Type | Utility |
|-------------|------|---------|
| has_title | Boolean | Page legitimacy indicator |
| title_length | Integer | Title structure analysis |
| title_has_urgency | Boolean | Urgency in page title |
| title_has_security | Boolean | Security impersonation |
| title_brand_mismatch | Boolean | Brand in title does not match domain |
| has_meta_description | Boolean | SEO legitimacy |
| has_meta_refresh | Boolean | Automatic redirection |

---

### 10. Encoding, Obfuscation & Evasion
| Feature Name | Type | Utility |
|-------------|------|---------|
| has_unicode_chars | Boolean | Homograph / spoofing detection |
| has_base64 | Boolean | Encoded payloads |
| has_hex_encoding | Boolean | Hex-encoded scripts |
| suspicious_encoding_score | Integer | Combined encoding risk |

---

### 11. Page Simplicity & Phishing Layout
| Feature Name | Type | Utility |
|-------------|------|---------|
| is_minimal_page | Boolean | Typical phishing landing page |
| is_simple_login_page | Boolean | Login-only phishing page |

---

### 12. External Resource & Domain Analysis
| Feature Name | Type | Utility |
|-------------|------|---------|
| num_unique_domains | Integer | Domain diversity indicator |
| external_resource_score | Float | Overall external dependency risk |
| has_privacy_policy_link | Boolean | Presence of privacy/terms/policy link |
| has_contact_info | Boolean | Presence of contact/support indicators |
| has_copyright | Boolean | Presence of copyright marker |

---