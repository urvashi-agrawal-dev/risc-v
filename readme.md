llm_used:
  name: Claude Sonnet 4.5
  provider: Anthropic
  access_method: Claude.ai web interface

prompts_used:
  prompt_1:
    snippet_topic: Cache block organization and CMO extensions
    prompt_text: |
      Extract architectural parameters from the following RISC-V snippet. 
      Architectural parameters include anything that is optional, 
      implementation-specific, variable, dependent on privilege, or described with 
      words like may, might, should, optionally.
      For each parameter, produce YAML fields:
      - name
      - description
      - type
      - constraints
      Only extract what is explicitly stated in the text. Do not infer anything.
      Return only YAML.
    
    parameters_extracted:
      - cache_capacity
      - cache_organization
      - cache_block_size
      - cache_block_address_range
      - cache_discovery_mechanism

  prompt_2:
    snippet_topic: CSR encoding and privilege-based accessibility
    prompt_text: |
      Extract architectural parameters from the following RISC-V snippet. 
      Architectural parameters include anything that is optional, 
      implementation-specific, variable, dependent on privilege, or described with 
      words like may, might, should, optionally.
      For each parameter, produce YAML fields:
      - name
      - description
      - type
      - constraints
      Only extract what is explicitly stated in the text. Do not infer anything.
      Return only YAML.
    
    parameters_extracted:
      - csr_accessibility

  common_prompt_structure:
    - Clear task definition
    - Explicit parameter type criteria
    - Structured YAML output format
    - Strict extraction constraints

prompt_refinement:
  development_approach: Iteratively built prompt to handle diverse RISC-V architectural concepts
  
  key_refinements:
    parameter_definition:
      - Defined multiple parameter categories (optional, implementation-specific, variable, privilege-dependent)
      - Added linguistic markers (may, might, should, optionally)
    
    output_standardization:
      - Enforced consistent YAML schema across different snippets
      - Required four specific fields: name, description, type, constraints
    
    extraction_discipline:
      - Added explicit "only extract what is stated" instruction
      - Prohibited inference with "do not infer anything" directive
  
  consistency_across_snippets:
    - Same prompt template applied to both snippets
    - Maintained uniform extraction criteria
    - Ensured comparable output structure

hallucination_avoidance:
  primary_directive: "Only extract what is explicitly stated in the text. Do not infer anything."
  
  techniques_applied:
    text_grounding:
      - Every parameter must have direct textual evidence
      - No extrapolation beyond stated information
      - Constraints field limited to explicitly mentioned requirements
    
    structured_constraints:
      - YAML format enforces organized extraction
      - Required fields prevent free-form hallucination
      - Standardized type categories (implementation-specific, privilege-dependent, etc.)
    
    explicit_boundaries:
      - Clear definition of what qualifies as architectural parameter
      - Specific trigger words and concepts listed
      - No assumptions about unstated behaviors
    
    verification_method:
      - Each extracted item traceable to source text
      - Type classification based on explicit language
      - Constraints derived only from stated requirements

  results_validation:
    snippet_1: Extracted 5 parameters, all directly mentioned in text
    snippet_2: Extracted 1 parameter with complete privilege-encoding details
    accuracy: No invented parameters, all extractions textually grounded