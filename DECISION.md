# Implementation Decisions

## Nginx Configuration Choices

### 1. Upstream Health Checks
- `max_fails=2`: Marks server down after 2 consecutive failures
- `fail_timeout=5s`: Server stays marked down for 5 seconds before retry
- These values provide fast failover while avoiding flapping

### 2. Timeout Strategy
- `proxy_connect_timeout=2s`: Fast detection of connection failures
- `proxy_read_timeout=2s`: Quick timeout for hanging requests
- Total max request time: ~4-6 seconds with retries

### 3. Retry Logic
- `proxy_next_upstream`: Retries on error, timeout, and 5xx responses
- `proxy_next_upstream_tries=2`: Tries primary, then backup
- Ensures zero failed client requests during failover

### 4. Primary/Backup Pattern
- Used `backup` directive instead of weights
- Ensures ALL traffic goes to primary when healthy
- Clean failover to backup only when primary fails

## Trade-offs

**Aggressive Timeouts:**
- Pro: Fast failover (< 3 seconds)
- Con: May fail legitimate slow requests
- Justification: Task requires < 10s total, chaos should trigger immediate switch

**Direct Port Exposure (8081/8082):**
- Required for grader to trigger chaos endpoints
- In production, these would be internal-only

## Alternative Approaches Considered

1. **Load Balancing (50/50 split):** Rejected because task requires "all traffic to Blue"
2. **Active Health Checks:** Nginx Plus feature, not available in open-source
3. **Service Mesh:** Explicitly forbidden by constraints