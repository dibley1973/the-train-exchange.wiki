## Audience:
For all members of the development team.

## Preface
for the sake of this document, the term PBI is an initialism for "Project Backlog Item". GitHub does not have PBIs as such but issues which are new features will be considered PBIs.

## **INVEST** guide
This is a standard guide which the development team should use to assess the readiness of PBIs.
Ref: https://www.agilealliance.org/glossary/invest/

  - **I**ndependent - The PBI should be self-contained and it should be possible to bring it into progress without a dependency upon another PBI or an external resource.
  - **N**egotiable. A good PBI should leave room for discussion regarding its optimal implementation.
  - **V**aluable. The value a PBI delivers to stakeholders should be clear.
  - **E**stimable. A PBI must have a size relative to other PBIs. (Future Goal) **_TBD_**
  - **S**mall. PBIs should be small enough to estimate with reasonable accuracy and to plan into a time-box such as a Sprint.
  - **T**estable. Each PBI should have clear acceptance criteria which allow its satisfaction to be tested


## Readiness Criteria:

### Critical
This covers all criteria we as a team feel we need to begin work upon a given PBI or BUG

- **For all (PBIs and BUGS)**
  - Described in sufficient detail, written in [User Story format](https://www.mountaingoatsoftware.com/blog/why-the-three-part-user-story-template-works-so-well)
  - Includes
  - Acceptance Criteria is complete, and can be used to verify the work is complete
    - (Preferred to be in either of the two formats
      - "_Given..., When..., Then..._"
      - "_It is acceptable when..._"
  - Ensure any dependencies are identified and risk of the work being completed is limited. For example, PBIS with dependency order, further information which blocks start of development

- **For PBIs**
  - Sizing has been completed (To discuss)
  - Wire frames added or linked where possible.
  - Sample files have been attached / data sources linked to the PBI (where appropriate)
- **For BUGS**
  - Clear STR (Steps to reproduce)
  - System Info (What hardware / platform / environment / device type) where applicable

### Optional
This covers other fields which can be useful when selecting the next work item to begin.
 -  Include screen shots of issues, (Obfuscate / redact personal / patient information were appropriate)