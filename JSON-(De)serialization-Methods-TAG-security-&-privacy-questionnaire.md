TAG review requires filling a [Security and Privacy questionnaire](https://w3ctag.github.io/security-questionnaire/).

1. What information might this feature expose to Web sites or other parties, and for what purposes is that exposure necessary?<br/> 

   These methods take data that are already being returned as part of the WebAuthn response and serializing or deserializing it into the JSON format. As a result, these methods do not expose any information, it modifies existing data provided by the origin and data that requires user consent to receive.

2. Do features in your specification expose the minimum amount of information necessary to enable their intended uses?<br/>
   
   No additional information is exposed by these methods, this is primarily a utility to marshal existing data into a preferred format for web developers.

3. How do the features in your specification deal with personal information, personally-identifiable information (PII), or information derived from them?

   For Credential Management in general, see the [Security and Privacy](https://w3c.github.io/webappsec-credential-management/#security-and-privacy) considerations. Serialization of the credential options and responses does not change handling of PII.

4. How do the features in your specification deal with sensitive information?

   Handling of PII is not changed, see 3 for how security and privacy is handled for Credential Management in general

5. Do the features in your specification introduce new state for an origin that persists across browsing sessions?

   No

6. Do the features in your specification expose information about the underlying platform to origins?

   No

7. Does this specification allow an origin to send data to the underlying platform?

   No

8. Do features in this specification enable access to device sensors?

   No

9. What data do the features in this specification expose to an origin? Please also document what data is identical to data exposed by other features, in the same or different contexts.

   This feature takes credential request options provided by an origin and credential responses that the user has consented to release to an origin and allows the data to be transformed wholly into JSON or from JSON. The data exposed is entirely identical to the data that already is given and received in a [WebAuthn ceremony](https://w3c.github.io/webauthn/#authentication-ceremony).

10. Do features in this specification enable new script execution/loading mechanisms?

    No

11. Do features in this specification allow an origin to access other devices?

    No

12. Do features in this specification allow an origin some measure of control over a user agent’s native UI?

    This does not effect the user agent's UI, as it is primarily a method to parse data for processing by the origin. 

13. What temporary identifiers do the features in this specification create or expose to the web?

    The serialization methods do not introduce new identifiers.

14. How does this specification distinguish between behavior in first-party and third-party contexts?

    The serialization methods do not change how Credential Management is handled for first-party vs third-party contexts. 

    For a general discussion on credential management, see [Cross domain credential access](https://w3c.github.io/webappsec-credential-management/#security-credential-access) and [Origin confusion](https://w3c.github.io/webappsec-credential-management/#security-origin-confusion).

15. How do the features in this specification work in the context of a browser’s Private Browsing or Incognito mode?

    Incognito or Private Browsing modes are not impacted by this method. 

16. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

    https://w3c.github.io/webappsec-credential-management/#security-and-privacy

17. Do features in your specification enable origins to downgrade default security protections?

    No

18. How does your feature handle non-"fully active" documents?

    In practice, a `navigator.credentials.get()` request will pause with the promise remaining unresolved, and may be resumed if the document becomes fully active again, however this is not impacted by or an impact to the method we're introducing.