Welcome to the pycentral wiki!

# Roadmap:

## Short-term:
1. Fix 'exit' anywhere in the SDK to prevent pycentral from quitting the process
2. Implement Retry logic post timeout error from Central
3. Fix bugs in refresh token class where conn.command should not be used as it contains active session. Use requests instead.
4. Fix device associate and unassociate modules for multiple device updates
6. Fix any issues with documentation
7. Add support for multi-threading and parallel API calls

## Long-term:
1. Auto-generate modules based on OAS file
2. Build workflows to enable user experience (MSP, onboarding, configuration).
3. Build infra for unit tests and function tests, write scripts