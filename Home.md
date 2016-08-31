# Installation

At the moment, the only way to install this library is via NuGet, or by downloading the source and building. Actual packages will come shortly.

# Usage

To use this library with SAML2, just add the following element to the _SAML20Federation_ section of the Web.config:


    <SAML20Federation>
        ...
        <AssertionProfile assertionValidator="SAML2.Profiles.DKSAML20.Validation.DKSaml20AssertionValidator, SAML2.Profiles.DKSAML20" />
    </SAML20Federation>


